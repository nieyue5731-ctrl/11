# Refactor Journal - Terraria Ultra Aesthetic Edition

## Phase 0: Baseline Snapshot

### Date: 2026-02-10

### Original State
- **Single file**: `index (92).html` - 24,673 lines
- **Structure**: All CSS, HTML, and JS inline in one monolithic file
- **Script blocks**: 53+ separate `<script>` tags
- **Style blocks**: 6 separate `<style>` blocks (one massive single-line inline style)
- **Patch layers**: ~10,000 lines of monkey-patch code (lines 14507-24437)

### Module Map (Original)
| Lines | Module | Responsibility |
|-------|--------|---------------|
| 1-17 | Inline CSS | Overlays, toast, UX panels, inventory, mobile styles |
| 18-1755 | Main CSS | Variables, reset, HUD, hotbar, minimap, crafting, loading, effects |
| 1757-1977 | Frost Theme CSS | Winter/frost visual theme |
| 1978-2098 | Performance CSS | Will-change, contain, GPU hints |
| 2102-2517 | TU_Defensive | Type guards, safe math, boundary checks, error reporter, world access |
| 2527-2612 | Event Utils | EventManager, safeGet/clamp/lerp duplicates, RingBuffer |
| 2616-2670 | ParticlePool | Object pooling for particles |
| 2674-2680 | PERF_MONITOR | Shim delegating to PerfMonitor |
| 3136-3807 | Core Utils | ObjectPool, VecPool, ArrayPool, MemoryManager, EventUtils, PerfMonitor, TextureCache, BatchRenderer, LazyLoader |
| 3884-4134 | DOM/Utils | Utils namespace, DOM helpers, PatchManager |
| 4141-4308 | GameSettings | Settings management with localStorage persistence |
| 4315-4335 | Toast | Toast notification system |
| 4342-4405 | FullscreenManager | Fullscreen API wrapper |
| 4410-4528 | AudioManager | WebAudio-based sound effects |
| 4533-4839 | SaveSystem | Save/Load with localStorage + IndexedDB fallback |
| 4846-5312 | UX Overlays | Pause/Settings/Help UI wiring |
| 5319-5658 | Constants | CONFIG, BLOCK enum, BLOCK_DATA, lookup tables |
| 5665-5726 | NoiseGenerator | Perlin/Simplex noise for terrain |
| 5733-6350 | TextureGenerator | Procedural block texture generation |
| 6355-6433 | Structures JSON | Dungeon/ruin/tree structure definitions |
| 6440-8664 | WorldGenerator | Terrain generation, biomes, ore placement, structures |
| 8671-8783 | ParticleSystem | Visual particle effects |
| 8790-9178 | DroppedItem/Manager | Dropped item physics and collection |
| 9185-9341 | AmbientParticles | Fireflies and background particles |
| 9348-9802 | Player | Player entity, physics, inventory |
| 9809-9991 | TouchController | Mobile touch input handling |
| 9998-11073 | Renderer | World rendering, sky, parallax mountains, lighting |
| 11080-11254 | CraftingSystem | Crafting recipes and logic |
| 11259-11309 | UIFlushScheduler | Batched UI update scheduling |
| 11314-11642 | QualityManager | Adaptive quality based on FPS |
| 11649-12138 | UIManager | HUD updates, hotbar, stats display |
| 12143-12257 | Minimap | Minimap rendering |
| 12262-12348 | Minimap Toggle | Expand/collapse minimap |
| 12353-13132 | InventoryUI | Full inventory panel UI |
| 13139-13412 | InputManager | Keyboard/mouse input handling |
| 13419-13505 | InventorySystem | Inventory data logic |
| 13512-14499 | Game | Core game class, loop, init, save/load |
| 14507-24437 | Patch Layers | ~10,000 lines of prototype patches |
| 24443-24498 | Bootstrap | Game initialization on window.load |
| 24499-24601 | Runtime Opt | Skip dark tiles in renderer |
| 24604-24669 | Health Check | Worker health, player position validation |

### Dependency Graph (Global Variables)
Key globals exposed via `window.TU`:
- `TU_Defensive` (defensive utilities)
- `TU.EventManager`, `TU.ParticlePool`, `TU.PatchManager`
- `TU.GameSettings`, `TU.Toast`, `TU.FullscreenManager`
- `TU.AudioManager`, `TU.SaveSystem`
- `TU.CONFIG`, `TU.BLOCK`, `TU.BLOCK_DATA`, etc.
- `TU.NoiseGenerator`, `TU.TextureGenerator`, `TU.WorldGenerator`
- `TU.ParticleSystem`, `TU.DroppedItem`, `TU.DroppedItemManager`
- `TU.AmbientParticles`, `TU.Player`
- `TU.TouchController`, `TU.Renderer`
- `TU.CraftingSystem`, `TU.QualityManager`, `TU.UIManager`
- `TU.Minimap`, `TU.InventoryUI`, `TU.InputManager`
- `TU.InventorySystem`, `TU.Game`
- `window.__GAME_INSTANCE__`, `window.game`
- `window.GAME_SETTINGS`, `window.Constants`
- `window.ObjectPool`, `window.VecPool`, `window.ArrayPool`
- `window.MemoryManager`, `window.PerfMonitor`, `window.TextureCache`

### Patch Chain End-State Table
| Method | Final Version From | Patches Applied |
|--------|-------------------|----------------|
| `Renderer.renderWorld` | game-patches-chunks.js | 4 overwrites |
| `Game._spreadLight` | boot/runtime-opt.js (final patch) | 2 overwrites |
| `Game.loop` | game-patches-perf.js | 2 overwrites |
| `Game._updateWeather` | game-patches-acidrain.js | 2 overwrites |
| `Game.init` | game-patches-acidrain.js | 1 overwrite |
| `Game.update` | game-patches-acidrain.js | 1 overwrite |
| `Game._writeTileFast` | worker-client.js | 1 overwrite |
| `TouchController._init` | (no patch - class is final) | 0 |
| `WorldGenerator.generate` | worker-client.js | 1 overwrite |
| `TileLogicEngine._initWorker` | game-patches-chunks.js | 2 overwrites |
| `TileLogicEngine._applyPending` | game-patches-chunks.js | 2 overwrites |
| `TileLogicEngine._flattenTiles` | game-patches-perf.js | 1 overwrite |
| `SaveSystem.save/load` | worker-client.js | 1 overwrite |
| `Renderer.drawTile` | boot/runtime-opt.js | 1 overwrite |

### Behavioral Baseline Checklist
- [x] Loading screen with progress bar
- [x] World generation (biomes, ores, structures, trees)
- [x] Player movement (walk, jump, sprint)
- [x] Block mining with progress bar
- [x] Block placement
- [x] Light propagation (BFS spread)
- [x] Water physics (tile logic engine)
- [x] UI: HUD, hotbar, stats, minimap, toast
- [x] Crafting system
- [x] Inventory management (drag, split, sort)
- [x] Save/Load (localStorage + IDB)
- [x] Weather system (rain, snow, acid rain)
- [x] Audio (WebAudio procedural)
- [x] Mobile controls (joystick, touch buttons, crosshair)
- [x] Fullscreen support
- [x] Settings persistence
- [x] Quality auto-adjustment
- [x] Parallax mountain background
- [x] Post-processing effects (bloom, vignette)

## Phase 1: File Extraction & Safe Cleanup

### Actions Taken
1. Renamed `index (92).html` to keep as reference
2. Created modular directory structure: `css/`, `js/core/`, `js/systems/`, `js/engine/`, `js/entities/`, `js/ui/`, `js/input/`, `js/performance/`, `js/workers/`, `js/boot/`
3. Extracted 4 CSS files from 6 style blocks
4. Extracted 53 JS files from script blocks
5. Created new `index.html` (358 lines) loading all modules in correct dependency order
6. Preserved structures JSON as inline `<script type="application/json">`
7. All HTML body elements preserved with enhanced accessibility attributes (aria-live, role="progressbar", role="toolbar", role="dialog")

### Dead Code Identified (with evidence)
- `RingBuffer`: Defined in event-utils.js, exported to `window.RingBuffer`. Search shows 0 references outside definition.
- `BatchRenderer`: Defined in utils.js, exported to `window.BatchRenderer`. Search shows 0 references outside definition.
- `LazyLoader`: Defined in utils.js, exported to `window.LazyLoader`. Search shows 0 references outside definition.
- `PERF_MONITOR`: Shim in perf-monitor-shim.js delegates to PerfMonitor. Only self-referential.

### Utility Deduplication
- `safeGet/clamp/lerp/safeGetProp/safeJSONParse`: Defined in TU_Defensive (authoritative), then redefined with guards in event-utils.js. The guards (`if typeof === 'undefined'`) ensure no conflict - TU_Defensive loads first.
