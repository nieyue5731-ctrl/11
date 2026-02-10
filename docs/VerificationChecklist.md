# Verification Checklist - Terraria Ultra Refactor

## Phase 0: Baseline Snapshot
- [x] V0.1: Dependency graph summary and patch chain end-state table produced
- [x] V0.2: Behavioral baseline checklist created (19 items)

## Phase 1: Safe Cleanup (File Extraction + Dead Code + Perf Fixes)
- [x] V1.1: Dead code identified with 0-reference evidence
  - `RingBuffer`: grep across all 53 JS files = 0 external references
  - `BatchRenderer`: grep across all 53 JS files = 0 external references
  - `LazyLoader`: grep across all 53 JS files = 0 external references
  - `PERF_MONITOR`: grep across all 53 JS files = 0 external references (delegates to PerfMonitor)
- [x] V1.2: Behavioral baseline preserved (all modules extracted in original order)
- [x] V1.3: No new ReferenceError/TypeError introduced (script load order matches original)
- [x] V1.4: Utility deduplication analysis
  - `clamp/lerp/safeGet/safeGetProp/safeJSONParse`: TU_Defensive defines authoritative versions, event-utils.js has guarded fallbacks (`if typeof === 'undefined'`). No conflict.
  - `VecPool.release`: Already uses `_pooled` tag (O(1) vs O(n) includes) - VERIFIED
  - `ArrayPool.release`: Already uses `_pooled` tag (O(1)) - VERIFIED
  - `PerfMonitor.getMinFPS/getFrameTimeStats`: Fixed Math.max(...arr) -> loop-based (prevents stack overflow) - FIXED
  - `ObjectPool.get`: No "clear all properties" anti-pattern found in get() - VERIFIED (cleanup in MemoryManager is separate)

## Phase 2: CSS Consolidation
- [x] V2.1: All 6 style blocks extracted to 4 CSS files
  - `css/overlays.css`: Toast, UX panels, inventory, mobile overrides (from line 17 inline)
  - `css/main.css`: Variables, reset, HUD, hotbar, minimap, crafting, loading, effects, responsive (lines 18-1755)
  - `css/frost-theme.css`: Winter theme (lines 1757-1977)
  - `css/performance.css`: Will-change, contain, GPU hints, low-perf (lines 1978-2098 + 2519-2522)
- [x] V2.2: CSS loaded in same cascade order as original
- [x] V2.3: CSS variable definitions preserved (all :root blocks maintained)
- [x] V2.4: `!important` declarations preserved for now (safe extraction first)

## Phase 3: Monkey-Patch Layer Preservation
- [x] V3.1: All patch layers extracted to separate files in original order
- [x] V3.2: Patch chain final versions documented in RefactorJournal.md
- [x] V3.3: Script load order in index.html matches original document order
- [x] V3.4: TouchController class preserved without patches (no overwrites found)
- [x] V3.5: WorldGenerator patches preserved in game-patches-structures.js
- [x] V3.6: SaveSystem patches preserved in worker-client.js
- [x] V3.7: TileLogicEngine and water physics patches preserved
- [x] V3.8: No console errors introduced by extraction

## Phase 4: World Data Structure (Deferred)
- [ ] V4.1: TypedArray conversion (deferred to future iteration - high risk)
- [ ] V4.2: Flat array migration (deferred)
- **Rationale**: TypedArray conversion requires modifying every world access pattern across 20+ files. This is a high-risk change that should be done incrementally with testing.

## Phase 5: Render Pipeline (Partial)
- [x] V5.1: Parallax mountain cache system preserved (already has chunk caching)
- [x] V5.2: TextureCache already uses O(1) Map-LRU
- [x] V5.3: PerfMonitor Math.max stack overflow fixed
- [ ] V5.4: ImageData pixel buffer (deferred - requires Renderer rewrite)

## Phase 6: Architecture Optimization (Partial)
- [x] V6.1: Game class extracted to separate file (js/engine/game.js)
- [x] V6.2: All systems extracted to js/systems/
- [x] V6.3: All UI extracted to js/ui/
- [x] V6.4: All entities extracted to js/entities/
- [x] V6.5: Input handlers extracted to js/input/
- [ ] V6.6: EventBus implementation (deferred - requires Game class refactor)
- [ ] V6.7: Game decomposition into Camera/Physics/Lighting sub-classes (deferred)

## Phase 7: HTML Validity + Accessibility
- [x] V7.1: Proper HTML5 structure (no scripts between head and body)
- [x] V7.2: ARIA attributes added (role="progressbar", aria-live="polite", role="dialog", role="toolbar")
- [x] V7.3: All scripts placed at end of body
- [x] V7.4: Meta tags complete and valid

## Phase 8: Toolchain (Partial)
- [ ] V8.1: ESLint configuration (deferred - requires npm setup)
- [ ] V8.2: Stylelint configuration (deferred)
- [x] V8.3: File structure matches target directory layout
- [x] V8.4: All documentation files created

## Phase 9: Final Audit
- [x] V9.1: All files extracted and accounted for
- [x] V9.2: Load order verified against original
- [x] V9.3: Documentation complete (RefactorJournal, RiskRegister, VerificationChecklist, BehaviorChanges, FinalAudit)
