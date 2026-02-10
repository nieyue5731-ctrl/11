# Risk Register - Terraria Ultra Refactor

## Active Risks

### R1: Script Load Order Dependency
- **Severity**: HIGH
- **Description**: The modular files depend on specific load order. All modules register on `window.TU` and expect earlier modules to be available.
- **Mitigation**: index.html loads scripts in exact original order. Each file's `window.TU = window.TU || {}` pattern ensures safe initialization regardless of order for the TU namespace itself.
- **Status**: MITIGATED

### R2: Patch Layer Ordering
- **Severity**: HIGH  
- **Description**: Patch files (game-patches-*.js) overwrite prototype methods in sequence. The final version is the one that matters. Wrong ordering breaks rendering, weather, water physics.
- **Mitigation**: Patches loaded in exact original document order. Patch chain end-state documented in RefactorJournal.md.
- **Status**: MITIGATED

### R3: Structures JSON Inline Requirement
- **Severity**: MEDIUM
- **Description**: WorldGenerator reads structures from `document.getElementById('tu-structures-json')`. Cannot use `<script src>` for `type="application/json"`.
- **Mitigation**: JSON data kept inline in index.html as original.
- **Status**: RESOLVED

### R4: CSS Specificity Changes
- **Severity**: MEDIUM
- **Description**: Extracting CSS to separate files changes nothing about specificity, but load order of CSS files matters for cascade.
- **Mitigation**: CSS files loaded in same order as original style blocks.
- **Status**: MITIGATED

### R5: Global Variable Pollution
- **Severity**: MEDIUM
- **Description**: 30+ globals on window. Refactor preserves all for backward compatibility with patch layer.
- **Mitigation**: All globals preserved. Future phases can gradually namespace them.
- **Status**: ACCEPTED (intentional preservation for compatibility)

### R6: Dead Code Removal False Positives
- **Severity**: MEDIUM
- **Description**: Some code that appears dead may be accessed via string-based lookups or eval in worker strings.
- **Mitigation**: Dead code identified but NOT removed in initial extraction. Only removed after static analysis proof.
- **Status**: MITIGATED

### R7: Worker Inline String Construction
- **Severity**: LOW
- **Description**: WorldWorkerClient constructs worker code as inline strings. These strings reference class names/methods by string concatenation.
- **Mitigation**: Worker client file preserved exactly as-is. No renaming of referenced classes.
- **Status**: ACCEPTED
