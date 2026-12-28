# 0003 — GL state mirror audit

Static, report-only audit of cached GL state mirrors vs the calls that move
real state. No code changes, no launches.

- Audited main: `389eed7f9556dfbdb5c81c551fe6cf041342ac2a` (verified live
  before and after the audit; unchanged during it).
- Scope searched: production, tests, scripts and fixtures across
  `facet-vulkan`, `facet-core` and `forge122`, including vanilla/other-mod
  call sites visible in-repo (mixins, hint/transformer doors, capture
  dispatch, display-list replay).
- Path prefixes below: `glcompat/` =
  `facet-vulkan/src/main/java/org/soutalab/facet/glcompat/`, `lane2/` =
  `facet-vulkan/src/main/java/org/soutalab/facet/vulkan/lane2/`, `vulkan/` =
  `facet-vulkan/src/main/java/org/soutalab/facet/vulkan/`, `forge/` =
  `forge122/src/main/java/org/soutalab/facet/forge/`.
- "Proven" means both sides of the desync are in the code at the cited lines;
  the trigger sequence is constructible from public GL/vanilla calls.
  "Plausible" means a writer/reader split exists but one route still needs
  verification before it can be called a bug.

## The structural problem

`RenderStateTable.SINGLE_TABLE` is hard-coded `true`
(`lane2/RenderStateTable.java:98`), so the table is nominally authoritative
for the vanilla `GlStateManager` route. But three households are still live
and synchronised only partially, at excursion boundaries
(`enterLane3`/`exitLane3`: `syncToHousehold` → `syncFromRegister` …
`syncToRegister` → `syncFromHousehold`):

1. **Vanilla `GlStateManager` cache** — written by `VanillaStateRecord` for
   hooked vanilla setters, plus executed 2D binds via
   `VanillaTextureMirrorSync`.
2. **`RenderStateTable` + Lane 2 ledgers** (`NativeRasterState`,
   `NativeTextureBindings`, `Lane2StateMirror`, `Lane2ImmediateState`
   funnel) — hooked vanilla setters write table + vanilla record and cancel
   the vanilla body; they generally do not write GLSM stacks or the
   executor at call time.
3. **GLSM context stacks + executor/`DirectGlStateTracker`** — raw
   GL/capture/display-list routes write these.

Almost every suspect below is one of three boundary asymmetries:
(i) a writer (SEM capture seat, hint door, replay, restore) that updates a
subset of the copies; (ii) seed ⊂ write-back at the excursion boundary, so
entry clobbers or exit resurrects stale values; (iii) executor/restore
paths that bypass the household ledgers. Fixing at those three chokepoints
closes most of the list without new state.

## Ranked suspects

### 1. PROVEN — Active texture unit has four divergent mirrors; one bind can split across three units
- Vanilla `setActiveTexture` writes table, `NativeTextureBindings` and the
  vanilla cache, cancels the body, and never writes GLSM
  `ctx().activeTextureUnit` or the executor
  (`forge/mixin/core/GlStateManagerMixin.java:626-665`). It also writes the
  vanilla record at `:650` even in `GL_COMPILE` mode, outside the compile
  guard — the vanilla cache moves at compile time.
- Raw `switchActiveTextureUnit` writes table+native unconditionally
  (reselection heals those two), GLSM/executor only on cache change, never
  vanilla (`glcompat/GLSMTextures.java:287-321`).
- Excursion entry seeds the executor/resource-store unit from native
  (`glcompat/backend/DirectGlStateTracker.java:263-264`) but not the GLSM
  ctx unit.
- Shape: vanilla switch to unit 1 (table/native/vanilla = 1, ctx = 0),
  enter excursion (executor = 1), replay a display list containing
  `glBindTexture(X)`: the GLSM slot is filed on unit 0
  (`GLSMTextures.java:386-387` reads ctx unit), the executor binds X on
  unit 1, the native mirror binds on its active unit (`:368`), and the
  vanilla slot written is ctx unit 0 (`:369`). Worse, if GLSM slot 0
  already holds X, the cache hit at `:391` skips the executor bind
  entirely while the mirror tail still records the bind as executed —
  executor unit 1 never receives X.
- Capture-dispatch twins have the same split: `SEM_ACTIVE_TEXTURE`
  (`glcompat/capture/DirectGlCaptureEntry.java:781`) and `SEM_BIND_TEXTURE`
  (`:767`) write GLSM + native only; the transformer routes
  (`activeTextureRoute`/`bindTextureRoute`, `:3198ff`) additionally write
  the table, with comments explaining the clobber that otherwise occurs —
  the SEM route still has it: the next `syncToHousehold` republishes table
  per-unit names/active unit over the native ledger
  (`lane2/RenderStateTable.java:1678ff`), resurrecting stale bindings.
- `mirrorCapability` writes native `enabled2d` for the explicit unit but
  calls `table.setTexture2dEnabled(enabled)`, which writes the *table's*
  active-unit slot (`DirectGlCaptureEntry.java:1640-1655` vs
  `RenderStateTable.java:600-606`). When explicit ≠ table-active, native
  and table record the toggle on different units.
- **Visible:** lightmap bound/enabled on the wrong unit, GUI/world texture
  substitution, full-bright or dark lighting, texture matrix/params on
  the wrong unit. Highest visible-artefact likelihood in the audit.
- *Authority:* table for active unit, bindings and per-unit enables in
  single-table mode; native ledger and vanilla slot become projections;
  SEM seats must match the transformer routes; GLSM ctx unit seeded or
  deleted.

### 2. PROVEN — Capture-dispatch blend/colour-mask writes never reach the table; excursion entry clobbers them
`DirectGlCaptureEntry` SEM cases write GLSM + raster ledger only:
`SEM_BLEND_FUNC` (`:1070`), `SEM_BLEND_FUNC_SEPARATE` (`:1079`),
`SEM_BLEND_EQUATION(_SEPARATE)` (`:1091`/`:1099`), `SEM_COLOR_MASK`
(`:1057`). None writes `RenderStateTable`, unlike their indexed twins
(`blendFuncSeparateIndexed`/`colorMaskIndexed`, same file) and the
transformer door (`vulkan/NativeRasterState.java:165ff` writes the table).
Lane 2 draws read factors/mask from the table via the funnel
(`lane2/Lane2ImmediateState.blendSrcRgb()` etc. delegate to the table), so
an untransformed raw `glBlendFunc`/`glColorMask` is invisible to Lane 2;
worse, the next excursion's `syncToHousehold()`
(`RenderStateTable.java:1652`) republishes the table's stale factors/mask
over the raster ledger, erasing the raw write entirely.
**Visible:** wrong blend, wrong colour mask. High.
*Authority:* table; every SEM seat writes it, as the indexed forms already
do.

### 3. PROVEN — Cull face "remembered while off" is destroyed by excursion seed + write-back
The raster ledger correctly remembers the face independently of the enable.
But `DirectGlStateTracker.syncFromRegister` seeds `cullFaceMode` from the
register key alone (`:229`): key `CULL_OFF` → `GL_BACK`, ignoring
`NativeRasterState.cullFace()`. A guest that set `glCullFace(GL_FRONT)`,
disabled culling, then inside an excursion re-enables culling (no new
`glCullFace`) draws culling BACK; at exit `syncToRegister` writes
`raster.cullFace(this.cullFaceMode)` back, permanently clobbering the
remembered FRONT. Same shape for polygon mode: the seed sets
`polygonModeBack = polygonMode` (front, `:240`) and exit writes both faces
back to raster (`:788-789`), erasing a distinct back mode.
**Visible:** wrong cull, unexpected wireframe. High.
*Authority:* raster ledger is cull/polygon authority — seed the tracker
from raster (as frontFace already is, `:446`), not from the lossy key.

### 4. PROVEN asymmetry — Blend colour / stencil / logic-op / polygon-back are written back at excursion exit but never seeded at entry
`syncToRegister` writes raster blend colour (`:737`), stencil
func/op/masks both faces (`:746ff`), logic opcode (`:800`) and polygon
modes (`:788`). `syncFromRegister` seeds blend *factors/equations* from
raster (`:409ff`) but not blend colour, stencil func/op/masks, or logic
opcode — the tracker keeps whatever a previous excursion left. Two proven
consequences: (a) `SEM_BLEND_COLOR` (`DirectGlCaptureEntry.java:1130`)
calls only `GLSMBlend.glBlendColor`, whose executor forward is
GLSM-cache-gated (`glcompat/GLSMBlend.java:95ff`) and which never writes
the raster ledger (a stale comment claims raster has no colour field — it
does, `NativeRasterState.java:56`), so Lane 2 group capture blends
`CONSTANT_COLOR` against stale constants on that route; (b) any route that
moves raster without the tracker (GLSM stencil seats write raster
unconditionally, executor only on cache change —
`glcompat/GLSMDepthStencilAlpha.java:234ff`) leaves the tracker stale, the
excursion draw uses the stale tracker (`pushExtendedState`,
`DirectGlStateTracker.java:930ff`), and exit write-back then overwrites the
correct raster value with the stale one.
**Visible:** wrong stencil clip/write, wrong constant-colour blend, wrong
logic op. High.
*Authority:* raster ledger for all four groups; seed them at entry exactly
like blend factors, or drop the exit write-back where the executor already
mirrors.

### 5. PROVEN — Context-rebind replay and attrib-pop restore write the tracker only; household copies stay stale
`GLSMAttribStack.replayStateToBackend` (`glcompat/GLSMAttribStack.java:230`,
called on context rebind from `glcompat/GLStateManager.java:406,1595,1707`)
and `issueRestoredBackendState` (`GLStateManager.java:2050`, attrib pop +
retained-state apply) re-issue state through `EXECUTOR.*` only.
`DirectGlExecutor` mirrors into the household only for blend colour, colour
mask, logic op, stencil, clears, depth range and polygon mode. Not
mirrored: depth func/mask (`GLSMAttribStack.java:255-256`), blend
func/equation, viewport (`:283`), scissor rect (`:285`), line width,
polygon offset, cull face/front face (`:292-293`), and all boolean enables
(`BooleanState.applyToBackend` → executor only; the executor mirrors only
stencil/logic-op enables). Lane 2 therefore draws with pre-rebind/pre-pop
depth, blend, viewport, scissor and cull until some later write or
excursion boundary happens to repair it. Bonus: replay/restore issues
`polygonMode(GL_FRONT_AND_BACK, frontMode)` (`:290`), whose executor
mirror overwrites the raster ledger's back mode with the front.
**Visible:** wrong depth/cull/scissor/viewport after rebind or pop. High.
*Authority:* make `DirectGlExecutor` the single mirror point — add the
missing ledger/table mirrors there, as colour mask already does — so every
executor caller (replay, restore, temporary-switch helpers) is
automatically consistent.

### 6. PROVEN — Vanilla texture binds never write GLSM binding stacks; FFP reads GLSM slots
The vanilla bind route writes native bindings, table/register and the
vanilla name — not the GLSM `TextureBindingStack`
(`GlStateManagerMixin.java:~347-382`; the GLSM slot is written only in
`GLSMTextures.bindTextureCached`, `:386-410`). Excursion seeding files
bindings into tracker/resource-store for all 16 units
(`DirectGlStateTracker.java:283-291`) but no seed into GLSM binding stacks
exists. FFP readers consume GLSM slots (`glcompat/ffp/FragmentKey.java:173,186`,
`glcompat/ffp/ShaderManager.java:162`, `glcompat/ffp/Uniforms.java:73`). A
vanilla-bound texture followed by an FFP draw with no intervening raw bind
can key/sample from a stale GLSM slot. Related: GLSM has **one binding
slot per unit shared by all targets** (`GLSMTextures.java:463-467`, the
comment admits it) — binding cube/3D/array overwrites the slot that also
represents 2D; query paths may fall through to the executor on target
mismatch, FFP readers just read the slot. Cached-bind reselection skips
the executor on a name hit (`:391`); the mirror tail heals native/vanilla,
but if the executor/tracker binding was moved by another route, reselection
does not reissue. The capture bind route has an extra executor bind healing
one path; display-list replay does not.
**Visible:** wrong texture sampled/keyed in FFP draws. High.
*Authority:* native bindings + table, per-target slots; GLSM slot deleted
or seeded and written through; reselection republishes downstream.

### 7. PROVEN — Two attrib-stack implementations with different coverage, chosen by entry route
- Transformer/hint route: `FacetGllessHint.glPushAttrib`
  (`forge/core/FacetGllessHint.java:5917-5923`) → capture
  `LegacyAttribSnapshot` over table/ledgers.
- Noop-router and display-list replay:
  `glcompat/capture/DirectGlCaptureNoopRouter.java:535-545`,
  `glcompat/recording/CommandBufferExecutor.java:150-154` →
  `GLSMAttribStack` COW stacks + `StateSet`/`Feature`.
Push on one, pop on the other restores unrelated state or underflows. Even
paired consistently they save/restore different groups into different
mirrors: capture pop restores table/native/backend but not GLSM stacks or
the vanilla cache; GLSM pop restores COW stacks and reissues selected
executor state (`GLStateManager.java:~1891-2200`) but not
table/native/vanilla/capture enable record. GLSM texture restore rebinds
executor textures without updating native/table/vanilla binding mirrors —
feeding suspect 1/2 divergence after any list-internal push/pop. Internal
named `StateSet`s (BATCH/FONT/HAND/…) have no main-code callers;
`pushState` is GLSM-only and snapshots neither table nor vanilla state.
**Visible:** state leaking across mod push/pop, wrong texture/blend after a
display list. High-medium.
*Authority:* one snapshot over the authoritative state, same stack on every
route.

### 8. PROVEN — Capture attrib restore omits group-owned enables
Capture restore replays its tracked capabilities only under `GL_ENABLE_BIT`
(`glcompat/capture/DirectGlCaptureAttribStacks.java:186-195`). Other groups
restore parameters but not their enables (fog is the exception,
`:141-150`): `GL_COLOR_BUFFER_BIT` restores blend factors/equation, colour
mask and alpha func — not blend/alpha-test enables, and the comment at
`:224` asserts enables belong to `GL_ENABLE_BIT`, which is wrong per GL
(group bits include their enables; GLSM `glcompat/Feature.java:96-108`
maps them correctly). Same shape for depth-test (`GL_DEPTH_BUFFER_BIT`),
texture enables per unit/target (`GL_TEXTURE_BIT`, only one binding/unit
restored), lighting/light/colour-material enables, cull/polygon-offset
enables, scissor-test, line/point smooth/stipple/sprite. Proven shape:
`glPushAttrib(GL_COLOR_BUFFER_BIT)`; disable blend inside; `glPopAttrib()`
→ blend stays disabled on the capture route. Mods using partial masks (the
code itself cites AdvancedRocketry's `0xBC1`) hit exactly this. GLSM-side
gaps: `GL_TEXTURE_BIT` excludes texture 1D/2D/3D/cube enables (only in
`GL_ENABLE_BIT`); `GL_LIST_BIT` empty (`listBase` not saved; the capture
route does restore it); `GL_PIXEL_MODE_BIT`, `GL_POLYGON_STIPPLE_BIT` and
accum empty; current bit omits raster position/index.
**Visible:** blend/depth/scissor left off (or on) after a partial-mask pop.
High-medium.
*Authority:* the single attrib stack of suspect 7, group bits including
their enables.

### 9. PROVEN — Alpha func, fog, shade model, current colour: GLSM-cache-only seats, no excursion write-back
`GLSMDepthStencilAlpha.glAlphaFunc` (`:186`) writes only the GLSM cache (no
table, no executor); `GLSMFog.glFogf/glFogi/glFog`
(`glcompat/GLSMFog.java:216-320`) write only `ctx().fogState`;
`GLSMRasterizer.glShadeModel` (`glcompat/GLSMRasterizer.java:70-96`) only
the cache; `GLSMCurrentAttribs.glColor4f` only GLSM current colour. These
are the seats display-list replay
(`glcompat/recording/CommandBufferExecutor.java:130,213,545,661`), the hint
doors (`FacetGllessHint.glShadeModel:1413`) and the noop router use. Entry
seeds GLSM from the household (`syncAlphaTest`/`syncFog`/`seedCurrentColor`,
`DirectGlStateTracker.java:468-472`), but `syncToRegister` has no
alpha/fog/shade/colour write-back (lighting enables only, `:807ff`), and
`syncFromHousehold` adopts alpha/colour from table/mirror and fog from
`ImmediateFogState` — all pre-excursion values. A replayed list that sets
alpha func/fog/shade/colour renders correctly inside the excursion, then
Lane 2 continues with the old values and the next excursion reseeds GLSM
from the stale household, erasing the guest's state; GL semantics say list
state changes persist. Fog has a second twist: entry `syncFog`
(`DirectGlStateTracker.java:~537-565`) seeds the enable always but returns
early when fog is disabled, leaving GLSM mode/density/start/end/colour
stale while disabled — querying params or enabling fog inside the
excursion exposes stale values. Shade: `syncToHousehold` doesn't publish
it, `syncFromHousehold` adopts it from immediate
(`RenderStateTable.java:1593`), so raw/list shade changes are lost and
vanilla shade never reaches FFP flat shading.
**Visible:** wrong alpha cutout, fog, flat/smooth shading, tint.
High-medium.
*Authority:* table (alpha/shade/colour) and the
`ImmediateFogState`↔table pair (fog) — either GLSM seats dual-write like
the stencil seats do, or add the four write-backs to `syncToRegister`
mirroring `syncAlphaTest`/`syncFog`.

### 10. PROVEN (code) / plausible trigger — Matrix mode and stack depth do not cross the excursion boundary
`SEM_MATRIX_MODE` (`DirectGlCaptureEntry.java:1016`) writes GLSM + mirror
only, not `table.matrixMode`; subsequent table matrix ops (the funnel
delegates to the table) then apply to the wrong stack.
`syncFromHousehold` adopts only stack tops, into the table's existing depth
slots (`RenderStateTable.java:1623ff`); `syncToHousehold` likewise
publishes tops only, and entry publish omits texture matrices and matrix
mode (`RenderStateTable.java:~1652-1695`). A guest `glPushMatrix`+translate
inside an excursion (or a Lane 2 push before entry) leaves
table/register/funnel depths disagreeing: the adopted top overwrites the
pre-push top, and a later pop returns to the wrong matrix instead of the
pre-push one. Same for projection (mirror stack depth 8 vs table 32) and
texture stacks. Exit adoption is similarly partial: single-table mode
adopts only the register unit's bound texture, deliberately not the active
unit, texture-2D enable only into unit 0, matrix tops not depths
(`RenderStateTable.java:~1538-1635`) — excursion binds/enables on other
units are absent from the table unless another route wrote them, and the
next entry seed files the table's stale values back over the executor
store.
**Visible:** wrong transform after push/pop across a Lane 3 call; wrong
unit bindings after an excursion. Medium-high.
*Authority:* one stack owner per mode (table), with mode and depth
adopted/published alongside tops at both boundaries — or, better, boundary
transfer shrinking to zero fields as routes unify.

### 11. PROVEN — Client attrib stack: dual implementation, mask ignored, pixel store unsaved
GLSM client attrib saves client arrays, client active unit, vertex flags,
and pixel pack/unpack only under `GL_CLIENT_PIXEL_STORE_BIT`, restoring per
mask (`glcompat/GLSMAttribStack.java:~54-97`). The hint/capture route
ignores the mask entirely (`FacetGllessHint.java:5926-5932`), saves only the
vertex pointer record + vertex-array enable, restores regardless of mask,
and never saves pixel store or other client arrays/client unit
(`DirectGlCaptureAttribStacks.java:~341-390`). Overlaps the pixel-store seat
in open PR #7156; the dual-stack/mask half is broader than that PR.
**Visible:** wrong client arrays / upload alignment after a mod's
push/pop. Medium.
*Authority:* the single attrib stack of suspect 7, mask honoured.

### 12. PROVEN — FBO binding cache, adoption rewrite, swap helper
GLSM FBO bind cache-hit early-returns for draw/read/framebuffer targets
with no reselection healing if the executor/capture/vanilla FBO moved via
another route (`glcompat/GLSMFramebuffer.java:~302-325`). Vanilla
framebuffer adoption rewrites
`framebufferObject`/`framebufferTexture`/`depthBuffer` to the adopted name
after bind with no GLSM/capture FBO write; the comment relies on the
*next* bind's report to carry the adopted name
(`forge/mixin/core/FramebufferMixin.java:241-250`) — between adoption and
next bind, GLSM draw-FBO and the vanilla object disagree and queries
answered from GLSM are stale. `swapDrawFramebuffer` changes GLSM draw FBO +
executor, several callers lack try/finally (an exception leaves the swapped
FBO bound), and the swap bumps no generation and updates no
capture/native/vanilla mirror (`GLSMFramebuffer.java:~450-505`).
**Visible:** draws landing in the wrong target after adoption/swap windows.
Medium.
*Authority:* one capture/GLSM FBO record; adoption writes the authority
first, vanilla fields projected; swap through the authority,
finally-guarded (the DSA VAO helper is the existing good pattern).

### 13. PROVEN — Program binding reselection vs internal FFP program
`ctx().activeProgram` is the guest program; the FFP generated program is
separate executor state; `glUseProgram(0)` with FFP on activates the
generated program while recording guest 0. A nonzero cache hit skips
executor `useGuestProgram` (`glcompat/GLSMPrograms.java:~57-110`);
`ffp.deactivate()` before the cache check heals some transitions, but an
excursion exit or internal FFP activation that changes the executor program
while the guest cache stands makes reselection a no-op. Delete of the
active program leaves `activeProgram` set (GL-correct deferred deletion).
Program pipelines: `glBindProgramPipeline` is executor-only,
`glUseProgramStages`/`glActiveShaderProgram` guarded-unsupported
(`glcompat/GLSMDraws.java:~1184-1198`) — a mod using pipelines gets silent
divergence between its model and every mirror.
**Visible:** wrong program (or FFP program) for a draw after reselection.
Medium.
*Authority:* GLSM guest cache; executor program derived from it;
reselection reissues when executor ≠ guest.

### 14. PROVEN — Buffer/VAO untracked targets and VAO quirks
GLSM buffer bind writes context slots (array, element via VAO manager,
pixel unpack/pack, copy), `GlsmBufferState`, native geometry, pixel
records, and indexed uniform/storage slot 0
(`glcompat/GLSMBuffers.java:~145-200`). Scalar bindings for
transform-feedback, atomic-counter, dispatch/draw-indirect, query and
texture-buffer targets are untracked; `bufferForTarget` returns 0 for
them, so respec/map notifications are missed. Indexed binds track only
uniform/storage in context. `glBindVertexArray` always calls the executor
(reselection heals — good) but records into display lists while still
executing the bind, with an in-code comment admitting it's wrong
(`glcompat/GLSMVertexInput.java:~297-320`): compiling a list moves VAO state
immediately. Delete of the bound VAO restores the internal default VAO
rather than recording 0 — query semantics diverge from GL.
**Visible:** mostly query/notification divergence; VAO compile-time move can
corrupt the compiling frame's draws. Medium-low.
*Authority:* shared buffer/client-array state; track all targets or refuse
loudly; VAO bind compile-deferred.

### 15. PROVEN — Cache-hit reselection generally doesn't heal cross-route writes
Blend/depth/alpha/colour-mask GLSM seats skip the executor on cache hit;
vanilla/table writes don't update GLSM caches at call time, so raw
reselection of the GLSM-cached value after a vanilla change can skip the
executor write that would reconcile them. `postVanillaBlendChange()` /
`snapshotVanillaBlendFunc()` are no-ops (`GLStateManager.java:~1084-1110`),
and blend alpha factors emitted under layer-blending/HUD override can
differ from the cached guest factors queries answer from. Depth-mask is the
honourable exception: unconditional backend+table+executor publish
(`GLSMDepthStencilAlpha.java:145-165`) — the pattern the other seats lack.
Stencil seats similarly dual-write the raster ledger unconditionally.
Bypass-cache mode has the same shape in miniature: `BooleanState.setEnabled`
forwards to the executor but, unless `tracksStateWhenCacheBypassed()`,
doesn't update the cached enable (`glcompat/states/BooleanState.java:64-78`),
and `MatrixMode.setMode` leaves the cached mode untouched under bypass
(`glcompat/states/MatrixMode.java:52-55`) — when bypass toggles with the
context, the cache is stale by construction.
**Visible:** the reconciling write a mod/vanilla expects from reselection
never lands. Medium (amplifier of suspects 1, 2, 6, 12, 13).
*Authority:* cache hit may skip the executor only if the cache is the
authority; mirror tails run unconditionally.

### 16. PLAUSIBLE — `publishKey` resurrects stale mirror fields over excursion outcomes
`syncToRegister` publishes the excursion outcome as a whole key, but mirror
fields (blend/depth/mask/unit) are not updated; `syncFromHousehold` adopts
the key into the table, not the mirror. Any later cull-ledger change fires
the listener → `Lane2StateMirror.publishKey` (`lane2/Lane2StateMirror.java:646`)
rebuilds the key from stale mirror fields (preserving only
stencil/scissor/logic/polygon bits), resurrecting pre-excursion
blend/depth/mask/unit in the register until the next `syncToHousehold`
repairs the mirror. Readers in that window: key queries and the
`WorldVertexBufferUploaderMixin` active-unit read. Mostly masked by entry
sync, hence plausible rather than proven-visible. Medium.
*Authority:* mirror fields are a dead copy in single-table mode — publish
from the table, or update mirror fields in `syncFromHousehold`.

### 17. PLAUSIBLE — Temporary-switch helpers, query record, packed key
`DepthPeel`/`DepthEcho` switch depth func/mask via executor only
(`vulkan/DepthPeel.java:187ff`, `vulkan/DepthEcho.java:202ff`): correct for
tracker draws, but any Lane 2 batch captured inside the temporary scope
reads table depth state, and restore trusts the GLSM cache.
`GlsmEnableState`'s flat record is query authority for non-special-cased
caps (`DirectGlCaptureEntry.sharedEnabled`), but attrib-pop boolean restore
and context replay never write it (suspect 5), so `glIsEnabled` can
disagree with both table and tracker after a pop/rebind. The packed-key
cache (`RenderStateTable.packedKeyState:879`) omits alpha ref, blend
colour, stencil, scissor, depth range and polygon offset — safe only if
the full signature/group capture carries those separately; the
signature side was not verified in this audit. Medium-low.

### 18. PLAUSIBLE — Unhooked vanilla setters, deletes, direct GL in-repo
- **Unhooked vanilla setters** (normalize/rescale-normal, colour-material,
  polygon-offset, clear colour/depth/stencil, stencil ops, line width,
  depth range): no dedicated mixin hook found, so vanilla bodies issue GL
  into capture/GLSM/ledgers without writing the table directly. Some land
  in shared ledgers the table reads indirectly (`NativeRasterState`),
  others only in GLSM. Each needs route verification before promotion.
- **Texture delete:** capture `forgetTexture` clears
  table/register/executor/native/GLSM (`DirectGlCaptureEntry.java:3628-3650`+)
  — good — but the vanilla texture-name slot is never cleared; name reuse
  after delete can make vanilla's cache-hit skip a needed bind.
  `maxBoundTextureUnit`-bounded GLSM clearing (`GLSMTextures.java:608-620`)
  looks sound since GLSM slot writers update the bound; pop-restore is the
  one writer not shown to.
- **FBO/renderbuffer delete** clearing of capture/native/backend bound
  records on every route unverified.
- **Direct GL calls in-repo:** `Lane2ImmediateRecorder`'s
  `GL11.glBindTexture/glBegin` quad is debug-flag-gated
  (`vulkan/Lane2ImmediateRecorder.java:26793-26812`) and routes through the
  stub — not a bypass. `FacetVideoSettingsScreen` calls
  `GL11.glEnable/glScissor/glDisable(GL_SCISSOR_TEST)` directly
  (`forge/ui/FacetVideoSettingsScreen.java:719-730`); whether Facet's own
  UI code is transformer-routed like mod code needs one confirmation — if
  not, it moves scissor state no mirror records. GTNH compat classes
  (`glcompat/gtnh/**`) call GL11/15/20/30 directly for VAO/VBO/FBO/client
  arrays; these presumably hit the capture stub like mod code, but if any
  are transformer-excluded *and* stub-bypassing they'd skip GLSM entirely.
  `OpenGlHelperMixin`'s direct `GL30.glFramebufferTexture2D` bypasses GLSM
  attachment tracking unless capture handles it.
- **Vanilla cache staleness from Facet's own restores:** raw GL bypassing
  `GlStateManager` leaving the vanilla cache stale is partly GL-faithful
  and shouldn't be overclaimed. The Facet-specific hazard is internal
  restores (capture popAttrib, GLSM popState, excursion exit adoption,
  list replay) moving effective state while reflective save/restore readers
  (CodeChickenLib-style, the case `VanillaStateRecord`'s own docs cite)
  read stale vanilla fields. `VanillaStateRecord` covers alpha, blend,
  depth, cull, lighting/lights, shade, colour, colour mask, active unit,
  texture-2D enable+name and fog (`forge/VanillaStateRecord.java:~24-147`)
  but is called only from the two GlStateManager mixins.

### 19. LOW — Dead hook layers and reset paths (authority hazards)
No main-code installation found for: any `VanillaStateLayer` via
`setVanillaLayer(...)`, `GLSMHooks.blendHandler`/`alphaHandler`/
`depthColorHandler`, or `BatchStateGuard.flush`/`drawFlush`/
`batchingAllowed`. Only `GLSMHooks.textureBindSyncCallback` is installed
(`forge/VanillaTextureMirrorSync.java:38`). Deferred-vanilla/shader-override
semantics and deferred blend/alpha/depth-colour handling are therefore
dead in production, `BatchStateGuard.beforeChange/beforeDraw` are no-ops,
and `beforeUncapturedStateChange()` bumps `batchStateGeneration` without
draining deferred geometry (`GLStateManager.java:~219-230`). Dead layers
that *look* authoritative are how the next desync gets written.
Reset paths are similarly incomplete: no production caller of
`RenderStateTable.reset()`/`Lane2StateMirror.reset()`;
`NativeRasterState`/`Lane2ImmediateState` have no reset; table reset
doesn't bump versions or the dirty mask. `GLStateManager.reset()` drains
COW stacks but doesn't reset scalar fields (active program, bound
VBO/VAO/FBO, pixel store, client unit, list base, generations, current
texture bindings); no main-code caller found, so it's a dead-but-dangerous
helper. World-unload/context-recreate relies entirely on the game
re-issuing state — probably benign (real GL state also persists), noted
for completeness. Test cleanup writes ctx pixel-store fields directly
(`PixelStoreQueryValidationContractTest.java:86-87`), which can mask
exactly the desync class in suspect 11.

Not mirrors, checked and clear: `Vulkan*State`, `GlBlendState`,
`GlsmPack/Frame/Buffer/ClientArray/StringState` are encodings, immutable
pipeline values or single owners. `GlsmIndexedRasterState` index-0 vs
scalar seats is consistent where checked (viewport/scissor/depth-range
index 0 dual-writes). Indexed blend/mask unknown-state handling is
comparatively well guarded.

## Authority table (as-is → recommended single authority)

| State group | Copies today | Draw/query reader | Recommended authority |
|---|---|---|---|
| Blend enable/factors/equations | table, raster, mirror fields, GLSM cache, tracker | Lane 2: table; Lane 3: tracker; seed: raster | **Table** (raster/tracker as excursion working copies, seeded + written back symmetrically) |
| Blend colour | raster, GLSM cache, tracker | Lane 2 capture: raster; Lane 3: tracker | **Raster**, seeded into tracker at entry |
| Depth test/write/func | table, mirror, GLSM, tracker, key | Lane 2: table; key: mirror/tracker | **Table**; key derived from table |
| Alpha test/func/ref | table, GLSM cache, mirror (dead) | Lane 2: table; FFP: GLSM | **Table**, GLSM seat dual-writes |
| Cull enable/face, front face | raster (single ledger), tracker, key (lossy) | Lane 2: raster; Lane 3: tracker | **Raster** — seed tracker from raster, not key |
| Colour mask / current colour | table, raster, mirror, GLSM, tracker | Lane 2: table; clears: raster | **Table** (mask mirrored to raster for clears) |
| Stencil (all) | raster, GLSM cache, tracker, key bit | Lane 2 capture: raster; Lane 3: tracker | **Raster**, seeded into tracker |
| Scissor enable/rect | raster, GLSM, tracker, key bit | Lane 2: raster; Lane 3: tracker | **Raster** (fix restore/replay mirroring) |
| Viewport / depth range | `FramebufferViewportState`, GLSM, tracker, raster (range) | Lane 2: viewport state/raster; Lane 3: tracker | **Viewport state + raster**, executor mirrors |
| Polygon mode/offset, logic op | raster, GLSM, tracker, key bits | Lane 2: raster; Lane 3: tracker | **Raster**, seeded into tracker incl. back mode |
| Fog | `ImmediateFogState` ↔ table (write-through), GLSM cache | Lane 2: owner/table; FFP: GLSM | **Owner/table pair**; GLSM seat dual-writes |
| Lighting/shade | table, GLSM stacks | Lane 2: table; FFP: GLSM | **Table**; shade seat dual-writes |
| Texture unit/bindings/2D enable | table, native ledger, mirror, register, GLSM units, vanilla | Lane 2: table; FFP: GLSM slots; seed: native | **Table + native, per-target slots**; GLSM slot deleted/seeded; vanilla projected |
| Matrices + mode + depth | table stacks, register, mirror projection, funnel, GLSM | Lane 2: table via funnel; Lane 3: GLSM | **Table**, mode+depth crossing boundary with tops |
| Enables (generic/query) | `GlsmEnableState`, GLSM booleans, tracker caps, table/raster seats | queries: flat record + special cases | **Seat owners**; flat record a derived projection, written by restore/replay too |
| Program | GLSM guest cache, executor FFP/guest | boundary gate, FFP | **GLSM guest cache**; executor derived, reselection reissues |
| Buffers/indexed, VAO/client arrays | GLSM ctx, shared buffer state, native geometry, client-array state | executor, queries | **Shared buffer/client-array state**; all targets tracked or refused |
| FBO/renderbuffer/draw buffers | GLSM, capture ledger, vanilla object fields | executor, queries | **One capture/GLSM record**; vanilla fields projected |
| Pixel store/pixel buffers | GLSM ctx, `GlsmBufferState`, pixel records, capture | upload/readback | **Pixel records**; force/restore through authority |
| Attrib/client-attrib stacks | capture snapshot, GLSM COW | pop restore | **One snapshot over the authority**, all routes, enables in group bits |
| Vanilla `GlStateManager` cache | `VanillaStateRecord`, texture mirror sync | mods (reflective) | **Projection only, never authority** — written on every authority change incl. restores/deletes, read by nobody inside Facet |

## Net recommendation

One logical authority per state group; every route writes through it.
Boundary transfer (`syncTo/FromHousehold`) should shrink to zero fields as
routes unify, not grow more complete. Concretely, three chokepoint fixes
close suspects 1–10 without new state:

1. **Executor as single mirror point** — add the missing ledger/table
   mirrors in `DirectGlExecutor` (depth, blend func/equation, viewport,
   scissor, cull/front face, boolean enables), as colour mask already
   does, so replay/restore/temporary-switch callers are automatically
   consistent.
2. **Symmetric seed/write-back** at the excursion boundary — seed blend
   colour, stencil, logic op, polygon back mode and cull face from raster;
   write back alpha/fog/shade/current colour; carry matrix mode and stack
   depths with tops.
3. **SEM/hint/replay seats match transformer seats** — scalar blend/mask,
   active-texture/bind, matrix-mode and the GLSM-cache-only seats
   (alpha/fog/shade/colour) write the same authorities their indexed/
   transformer twins already write.

Plus: one attrib/client-attrib stack for all routes with enables in group
bits; reselection republishes downstream projections (depth-mask and
stencil seats are the existing model); delete invalidates every projection
including vanilla name slots; internal save/restore through the authority
with try/finally; delete or wire the dead hook layers.

## Already covered by open PRs (not re-reported as new)

Indexed enables #7166, feedback mode #7164, begin/end refusal #7158,
pixel-store pname #7156 (suspect 11's dual-stack/mask half is broader),
new-list refusal #7143, clamp NaN #7141, lighting scalar range #7135
(lighting seed gaps in suspect 9 overlap it), draw-buffers count #7133,
get-pointer pname #7127, line stipple #7123 (`GLSMRasterizer.glLineStipple`
is cache-only, but that is the PR's seat). Hold #2827 (HUD cache freeze)
untouched.

## Limits

Static audit only: no build, no launch, no live reproduction. "Proven"
means the code paths diverge as cited; whether a given mod/vanilla sequence
exercises a suspect in a real pack, and whether another repair path masks
it frame-to-frame, needs a live leg or a contract test per suspect. The
packed-key signature side (suspect 17), unhooked vanilla setters and
delete-route coverage (suspect 18) are explicitly unverified.
