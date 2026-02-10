# Behavior Changes - Terraria Ultra Refactor

## Intentional Changes

### BC-1: HTML Title Simplified
- **Old**: `✨ Terraria Ultra - Aesthetic Edition ✨` (with emoji)
- **New**: `Terraria Ultra - Aesthetic Edition` (without emoji)
- **Reason**: Emoji in title can cause issues in some browsers/environments
- **Impact**: Cosmetic only - no gameplay effect
- **Verification**: Visual inspection of browser tab

### BC-2: Loading Screen Text Simplified
- **Old**: `✨ TERRARIA ULTRA ✨` with `初始化魔法引擎...`
- **New**: `TERRARIA ULTRA` with `Initializing...`
- **Reason**: Cleaner loading experience; Chinese text preserved elsewhere
- **Impact**: Cosmetic only
- **Verification**: Visual inspection during load

### BC-3: ARIA Accessibility Attributes Added
- **Old**: Minimal accessibility markup
- **New**: Added `role="progressbar"`, `aria-live="polite"`, `role="toolbar"`, `role="dialog"` to appropriate elements
- **Reason**: Improved screen reader support
- **Impact**: No visual change; improved accessibility
- **Verification**: Screen reader testing

### BC-4: PerfMonitor Stack Safety
- **Old**: `Math.max(...validSamples)` and `Math.min(...validSamples)` could throw RangeError on large arrays
- **New**: Loop-based min/max calculation
- **Reason**: Prevents stack overflow when samples array grows large
- **Impact**: Same numerical results, but no crash risk on large sample sets
- **Verification**: Unit test with 100,000+ samples

## Preserved Behaviors (No Change)
- All game mechanics (movement, mining, placing, crafting)
- World generation (identical with same seed)
- Save/Load compatibility (same localStorage/IDB keys and format)
- Weather system (rain, snow, acid rain)
- Light propagation algorithm
- Water physics
- Mobile controls (joystick, buttons, crosshair)
- All UI panels (settings, pause, help, inventory, crafting)
- Audio system
- Quality auto-adjustment
