# Task 0004: Per-frame allocation audit — render hot path

Static audit only, no code changed, no Minecraft run. Base: `souta-lab/facet`
main `389eed7f9556dfbdb5c81c551fe6cf041342ac2a` (2026-12-28). Frequencies are
structural estimates from the call graph (per frame / per section rebuild /
per draw / per group); census numbers quoted are comments already in the code,
not new measurements. No frame-time claim is made from this audit — each fix
still needs the usual equality + before/after measurement before landing.

## Headline

The hot path is already heavily de-allocated: mesher scratch is preallocated
fields, terrain draw submission is indirect with grow-only packed-command
scratch, descriptor/pipeline binds are per pass not per draw, frame
begin/finish and present allocate nothing on the ordinary path, and the raw
upload path borrows mesher arrays. What remains concentrates in four shapes:

1. **Snapshot cloning while streaming** — slot-table and timing snapshots copy
   whole arrays/maps per frame whenever sections upload (i.e. every frame
   while flying through generating terrain).
2. **Per-group object quartet** — every closed immediate group allocates
   group + stamp + mesh + region; `obtain`/`recycle` exist but do not pool.
3. **Single-slot memos defeated by A-B-A alternation** — lightmap/colour/
   scissor/matrix snapshots reuse only the immediately previous value, so
   alternating entities allocate per instance.
4. **Per-section column concatenation** — aux/mid/midBlock columns are
   concatenated into fresh arrays per rebuild, copied again into staging,
   and retained per resident.

Three shared primitives cover most of the list, per the shared-shape rule
(one small allocation-free primitive for repeated semantics, not one-off
hacks): an **epoch/frame-slot snapshot ring**, a **bounded obtain/recycle
pool**, and a **ring memo for immutable small-array snapshots** — plus a
per-layer column-run writer for the terrain columns.

Overlap check: no open PR touches these sites (open Vulkan PRs #7003 worker
frame direction, #6104/#6105 deferred-destroy lifetime are adjacent —
pooling fixes below must respect that lifetime work). The queued second-round
perf candidates (packed pipeline keys, probe-once, sampler ledger, snapshot
fallback) are related probe/key work, distinct from the allocation sites
here; none of the sites below is already landed or queued as-is.

## Ranked sites

Paths: `FV/` = `facet-vulkan/src/main/java/org/soutalab/facet/vulkan/`,
`FG/` = `forge122/src/main/java/org/soutalab/facet/forge/terrain/`.

### 1. Slot-table snapshot: 8-array clone set per frame while sections stream — proven hot flying
- `FV/terrain/lane1/TerrainSectionStore.java:1883-1892` `snapshotSlotView`:
  `new SlotView()` + `Arrays.copyOf` of descs/layers/axisFaceCounts/
  translucentCentroids/translucentCoplanar/sectionCoords/activeSlots/
  translucentSlots, sized by slot high-water. Twin `captureSlotTableSnapshot`
  `:2024-2032` (shared-cache logic means only one clones per epoch). Same
  family: `descriptors()` `:1748`, `snapshot()` `:2562-2581`.
- Frequency: memoized on mutation, zero on steady frames; flying through
  generating terrain uploads/evicts every frame (drain cap 24/frame), so
  per frame, ≈33 B/slot plus lists — thousands of sections at modpack
  render distance. Largest recurring allocation in the audit.
- Fix: epoch ring of 2–3 reusable snapshot array sets recycled after the
  holding worker frame completes, or page-level copy-on-write (clone only
  touched 256-slot pages). Shared-shape: one epoch-snapshot-ring primitive
  also serves `descriptors()`/`snapshot()` and finding 7/12.
- Risk: **risky** — cross-thread lifetime; the clone exists so worker
  culling cannot race MC-thread uploads. Needs the frame-slot lifetime proof.

### 2. Four heap objects per closed immediate group — proven hot
- `FV/ImmediateGroup.java:382-385` `obtain` always `new ImmediateGroup`;
  `recycle()` `:388-396` only closes the geometry lease; pool counters
  unused. `GroupStamp.obtain` `:564-566` likewise; `recycle` empty.
  Mesh+region: `FV/VulkanFrameArena.java:162` `new VulkanDynamicMesh(this,
  new Region(slot))`, ring form `:180`.
- Frequency: per closed group; in-code census ~112–180 group opens/frame,
  plus model-instance runs (`FV/ModelReplay.java:746/:774/:940/:957`).
- Fix: pool all four (or fold stamp/region fields into pooled group/mesh),
  recycling only at existing retire/discard points. Shared-shape: one
  bounded pool primitive for the repeated obtain/recycle shapes.
- Risk: **risky** — groups are held by recorded/retired lists, async stream,
  second-slot stash, capture holds, deferred packets; full holder audit
  first, and it interacts with #6104/#6105 lifetime work.

### 3. Single-slot snapshot memos defeated by A-B-A alternation — proven hot
- `FV/CopyReadSide.java:892-902` lightmap pair (comment: previously 2% of
  client-thread allocation, one pair per model instance). Same shape:
  `ImmediateFogState.snapshot()` `:477`, `FV/GroupLighting.java:26-48`
  (20-float clone) and `:72-90`, `FV/GroupChange.java:143-157` texture
  affine, `FV/Lane2ImmediateRecorder.java:3745-3753` group colour,
  `:22778-22786` scissor, ~`:22790` matrix share, `:26506+` tint decode.
- Frequency: per group/model instance whenever the value differs from the
  previous one — per entity in mixed-light/colour scenes.
- Fix: 4–8-entry ring memo. Precedent in-tree: `ImmediateGroup.java`
  ~`:360-375` already uses a 4-slot shared-state ring because modded frames
  alternate across a handful of states. Shared-shape: **clearest case** —
  one ring-memo primitive for immutable `float[]`/`int[]` snapshots; also
  covers finding 11.
- Risk: medium — prove handed-out arrays are never mutated; equality
  semantics differ per site (`==` vs `Arrays.equals`, NaN/−0.0f).

### 4. Aux/mid/midBlock column concatenation per section upload, copied again — proven hot per rebuild (pack on)
- `FG/MeshBuffers.java:811/:833/:856` fresh `short[]`/`int[]`/`float[]`
  concatenated columns; raw twins `FV/terrain/lane1/SectionGeometryRaw.java:
  293/315/337`. Called from `FG/ZeroCopyStaging.java:87-89`, then
  `MemorySegment.copy` again into staging `:170/:181/:187`; arrays retained
  by `Resident` (`TerrainSectionStore.java:1373-1379`), dropped on
  rebuild/evict.
- Frequency/size: per section rebuild, 26 B/quad with all three columns
  (shaderpack) — tens of KB dense section, allocated + memcpy'd twice,
  retained per resident. The light column already escaped this shape
  (per-layer bulk runs); these are the remaining instance of same semantics.
- Fix: write per-layer runs straight into the staging segment (as
  axis/general/light do at `ZeroCopyStaging.java:134-166`), retain nothing,
  materialize concatenated column only on the rare requirements-change seat;
  or slot-keyed retained-array pool. Shared-shape: one column-run writer
  for aux/mid/midBlock/light; pool also serves findings 9/13.
- Risk: risky-ish — retention contract must be preserved or re-derived.

### 5. Pool caps far below pending cap → large-object churn under backlog — hot generating fast
- `FG/TerrainBuildScheduler.java:84-85` `maxPooledBuffers = meshThreads*2`,
  `maxPooledSnapshots = meshThreads*4`, but `MAX_PENDING_BUILDS = 96`
  (`FG/FacetTerrainDriver.java:68`); completed builds hold buffers until
  drained (≤24/frame). Pool miss → `new WorldSectionSnapshot()` (`:121`,
  ~87.5 KB arrays) or `new MeshBuffers()` (`:281`, ~30 arrays); release over
  cap drops the object (`:368-380`).
- Fix: size pool caps to the pending/drain-aware bound, or bounded ring
  recycling oldest completed build's buffers. Shared-shape: same
  bounded-pool primitive for snapshots/buffers/columns (raw pool `:53` is
  uncapped — inconsistent).
- Risk: **safe** mechanically; pinned-heap tradeoff is the decision.

### 6. Deferred-frame packet, ops, group-list copies — default-on async path
- Full-frame async defaults on (`FV/FullFrameRenderThread.java:33`).
  `FV/FrameCoordinator.java:4165` `new DeferredFramePacket` per deferred
  frame; packet allocates `ArrayList<Op>(16)` (`FullFrameRenderThread.java:
  134`). Ops + list copies + clear snapshot per flush window:
  `Lane2ImmediateRecorder.java:29649/:29691/:29722`, `:29697/:29729`,
  `FV/FramebufferClearState.java:73-74`. Finish/present op
  `FV/PresentSwapchain.java:1144`.
- Fix: extend existing per-frame-slot Lane 1 op pooling
  (`FV/VulkanBackendAdapter.java:431-435`, helpers `:1175-1194`) to these op
  kinds; swap/reuse group-list storage; pool packet per slot.
  Shared-shape: same pooled-op primitive as Lane 1.
- Risk: medium/high — worker-thread ownership proof per op kind.

### 7. Timing snapshot copies two HashMaps per submission — proven hot
- `FV/FrameCoordinator.java:5138-5145`: `new HashMap<>(timestampPasses)` +
  `new HashMap<>(timestampPackPassNames)` + two `Arrays.copyOf`, gated only
  on timestamps written — effectively per submission steady-state. Each copy
  allocates map + table + node per entry.
- Fix: ring of reusable snapshot slots with primitive parallel arrays, or
  swap accumulator maps with pooled empties. Shared-shape: per-slot snapshot
  ring, same as findings 1/6.
- Risk: medium — async readback; ring depth must cover in-flight submissions.

### 8. CCL/dynamic cell capture: collections, string key per quad, iterator per quad — hot in modpacks
- CCL: `FG/ForgeBlockFaceData.java:4436-4440` `new HashSet`/`HashMap`/
  `BufferBuilder(4096)` per cell per rebuild; `:4443` `BlockRenderLayer
  .values()` clones enum array per cell (cached `MODEL_LAYERS` exists
  `:4193`); `:4484` `StringBuilder` key + `toString()` per quad retained in
  `seen`; boxing `:4529-4532`.
- Dynamic: `:4323` `new QuadDedup()` per cell → `IdentityHashMap` +
  `ArrayList` (`:3392-3393`), `Boolean.TRUE` boxing per quad; `:3456`
  iterator over `format.getElements()` per captured quad (also
  `:3657/:3706`); `:4155` `new BlockPos` per offset cell.
- Fix: clear-and-reuse scratch set/map/buffer/dedup (render-thread capture,
  single-owner like existing `dyn*` lists); dedup key as packed longs in
  open-addressing long set; cache format offsets per `VertexFormat`
  identity; `MutableBlockPos`. Shared-shape: primitive long-set/dedup
  scratch shared by both paths.
- Risk: **safe** — semantics identical; dedup equality must stay exact.
  (Vanilla `getQuads` list allocation is outside Facet's control, not
  counted.)

### 9. Translucent centroids array per build — hot translucent-heavy
- `TerrainSectionStore.java:2784` `new float[(axisCount+generalCount)*3]`
  in `reducePackedTranslucent` per build, plus `new PlaneTracker()` /
  `new TranslucentMeta(...)`; retained per resident, replaced per rebuild.
  12 B/translucent quad.
- Fix: reuse previous resident's array when capacity suffices (slot pool,
  finding 4), length passed separately; fold tracker fields into locals.
- Risk: **safe** if draw stage reads count from `LayerRange` (it does) and
  stale tail is never read — needs that audit.

### 10. Per-build task bundle: ~8 small objects + 3 capturing lambdas per section issued — hot by count
- `FG/TerrainBuildScheduler.java:199` `new CompletableFuture`, `:202`
  `new MeshTask`, `:232` `new AtomicBoolean`; `FG/FacetTerrainDriver.java:
  3029/:3043` capturing lambdas, `:3322-3340` fresh capturing `Consumer`
  per issue, `:3009` `new int[1]`, `:206` `new MesherOptions` per build
  (pack active). Per staged section `FG/ZeroCopyStaging.java:76-77/:127-129/
  :192/:197`; per upload `FV/terrain/lane1/Lane1TerrainFrontend.java:1444`
  `new ChunkRetirement`; per residency `TerrainSectionStore.java:1344/:1387/
  :1501`.
- Frequency: 4–12 issues + up to 24 uploads/frame → hundreds of short-lived
  objects/frame while flying.
- Fix: fold release/pre-mesh/stager state into `MeshTask` fields, volatile
  int + VarHandle CAS instead of `AtomicBoolean`, cache pack
  `MesherOptions`, `rawFp` as task field. Shared-shape: pooled build-task
  ring subsumes future/task/lambdas/box.
- Risk: safe-to-moderate — exactly-once release semantics preserved.

### 11. Single-slot `ActiveRenderTargets` vs rotating swapchain views — safe win
- `FV/VulkanBackendAdapter.java:968-975`, duplicated `:1458-1465`: rebuild
  (targets + `List.of` + two `RenderTargetView`s) whenever `colorView`
  differs from the single cached entry; borrowed swapchain image rotates
  per frame, so it misses first terrain pass most frames.
- Fix: small ring cache keyed by view; deduplicate construction sites.
  Shared-shape: ring memo (finding 3).
- Risk: **safe**.

### 12. Lane 3 result records + `MemorySegment.ofArray` per draw/dispatch
- `FV/VulkanDirectGlSink.java:3196` `new UniformDraw`, `:3368/:3407`
  `new ProgramSetDraw` including cache hits; `MemorySegment.ofArray`
  wrappers `:3051/:3163` per call. Per accepted Lane 3 draw/dispatch with
  uniforms/blocks; `UniformSnapshot` already reusable scratch.
- Fix: scratch result fields / caller locals; cache segment wrapper per
  program.
- Risk: safe-to-medium — verify synchronous consumption; `blockBuffers`
  pinned by capture holds.

### 13. Exact-size grow in draw stage → realloc per increment while streaming
- `FV/terrain/lane1/TerrainDrawStage.java:1402/:1409` `Arrays.copyOf`
  exact fit; `:1331-1332` exact `new int[capacity]`. Every frame command
  count exceeds previous max, whole array reallocs + copies. Neighbouring
  grows double correctly — these are outliers.
- Fix: geometric growth; one `grow(int[], needed)` helper for the draw
  stage. Risk: **safe**.

### 14. Snapshot capture seat: palette array, TE iterator, lambdas per section
- `FG/ForgeSectionScanner.java:132` `new IBlockState[paletteScan]` per cold
  palette scan; `:643/:1533` TE map `values()` + iterator per section
  capture; `:1558` capturing lambda, `:1352` `new TintStats`, `:1204` nine
  capturing sink lambdas per section (Fluidlogged present); `:703`
  `new ClonedColumnSlice` per column miss — columns have no reuse pool
  unlike section slices.
- Fix: thread-local palette scratch; hoist TE iteration once per chunk;
  reusable scratch sink objects; column pool mirroring section pool
  (finding 5). Risk: **safe** (render-thread single-owner).

### 15. Font `Run` per text run; `BatchPlan`/`BatchTextureBinding` per segment
- `FV/FontBatch.java:1039` `new Run` (~9.5/frame profile, dozens GUI-heavy;
  sink synchronous, retained form copies fields). Fix: reusable mutable
  `Run`, likely two slots. Risk: medium (reentrancy/ordering).
- `FV/batch/ImmediateBatcher.java:266/:343` `new BatchPlan` per non-empty
  segment (arrays already reused); `Lane2ImmediateRecorder.java:28313`
  `new BatchTextureBinding` per texture slot per segment. Fix: reusable
  plan view / struct-of-arrays bindings. Risk: medium (offload retention).

### 16. Descriptor cache-miss retire lambda + boxed pool accounting; per-frame smalls
- `VulkanDirectGlSink.java:1361/:3413` capturing retire lambdas +
  `FV/VulkanContext.java:9808` `new RetiredCleanup`, iterator drain
  `:9827`; boxed `List<Long>`/`List<Integer>` pools `:302-303` box per set
  allocation. Per distinct sampler tuple per frame generation; cache hits
  clean. Fix: primitive pool arrays, data-oriented retire entries,
  index drain. Risk: medium (descriptor lifetime).
- Per frame: capturing lambda + `Consumer<Boolean>` boxing
  `FrameCoordinator.java:5115-5117`; present fallback one-element arrays
  `VulkanContext.java` `facet$submitDeferredExternal`. Fix: fields on pooled
  entry, non-capturing callback. Risk: safe-to-medium.
- Pack snapshot per packed frame: `FV/PackTerrainSnapshot.java:140/:177/
  :182/:186-196` list + lambda + record per shadow block entity. Fix:
  primitive parallel arrays in frame-slot ring (finding 1). Risk: moderate.
- Cluster-bounds `new int[clusterCount]` per build
  `FV/terrain/lane1/ClusterBoundsPacker.java:205/:173`. Fix: worker scratch
  / write into publish target. Risk: **safe**, fold into finding 4.
- Per-frame view/pose smalls: `FV/FrustumExtractor.java:22/:116/:129`,
  `Lane1TerrainFrontend.java:1820/:2005`. Fix: existing scratch overloads.
  Risk: **safe**, tiny.
- Entity gatherer iterator per tick
  `forge122/.../entity/EntityGatherer.java:136`. Risk: medium
  (weakly-consistent iteration contractual).

## Conditional-hot (not default — rank only if the mode is on)

- Shader-pack capture: `Lane2ImmediateRecorder.java:15891-15902` small
  arrays + `DrawConstants` per captured batch; legacy `:15929/:15932`
  `new byte[vertexCount*stride]`, matrix clones. Medium risk — captured
  payload must not alias shared constants.
- Vanilla Lane 2 fast path (off by default, `VanillaLane2FastPath.java:
  52-53`): `StateSnapshot` + capturing lambda per batch; would rank near
  top if enabled. Fix: struct-of-arrays rows.
- GUI item bake (off by default): `GuiItemBakeController.java:214`
  `new ScaledResolution` per item. Fix: cache scale factor. Safe.
- HUD cache (defaults off): `HudScheduler.java:254`, `HudPassPartition.java:
  81-103` partition arrays/records per redraw cycle; fingerprint vanilla
  calls `HudCacheController.java:1265/:1297/:1355/:1361` (implementations
  outside Facet — call-site risk only).

## Proven cold / load-only / already optimised (do not spend seats here)

- Mesher core emission: preallocated scratch, doubling growth; census
  allocations gated to watched sections.
- Terrain draw submission: indirect, per-pass binds, grow-only scratch;
  LWJGL stack `calloc` is not heap churn.
- Face-data bake / CTM atlas: load/reload-time; CTM resolve thread-local
  scratch; first-use caching only.
- `FrameCoordinator` begin/finish, present success path: no ordinary-path
  allocation; per-slot scratch; cached strings.
- Prepare/pipeline/sampler caches: hits allocate nothing; miss-only
  construction; reusable lookup keys.
- Allocating helper forms with no main-tree callers (test-only):
  `facet$mirroredColor`, `facet$twinDraw`, `facet$viewportScissorRect`
  (the `...Into` form is what hot callers use).
- Terrain worker prototype clones: default off. Object-form upload: legacy
  seat, driver uses raw/staged. Instruments: gated/watched only.

## Suggested order

Safe first: 5 (pool caps), 11 (ring cache), 13 (geometric grow), 8
(capture scratch), 9 (centroid reuse), 14 (scanner scratch). Then the
shared primitives with lifetime proofs: 3 (ring memo), 1+6+7 (snapshot/op
rings), 2 (group pool, after holder audit + #6104/#6105 settle), 4 (column
writer). Each landed fix should carry equality evidence and before/after
numbers per repo practice; allocation counts from a profiler run would
confirm the static ranking before the risky lifetime work starts.
