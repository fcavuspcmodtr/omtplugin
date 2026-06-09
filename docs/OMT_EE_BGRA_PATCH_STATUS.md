# OMT-EE Experimental BGRA Mode Patch v1 - Status

## Patch Overview
This patch introduces experimental BGRA mode handling to the OMT plugin, adding validation and diagnostic logging for BGRA/BGRX video format processing.

## Core Changes

### Modified Files
- **src/OBS.cs**: Added P/Invoke for `obs_data_set_default_bool()` 
- **src/OBSOutputSettings.cs**: Added experimental BGRA mode configuration support
- **src/OBSOutput.cs**: Enhanced BGRA/BGRX format handling with conditional logging

### New Configuration
- **Property**: `ExperimentalBGRA` in OBSOutputSettings
- **Setting Key**: `experimentalBGRAProperty` (persisted in configuration)
- **Default**: `false` (disabled)

## Features Preserved

### NV12 Path
✓ Stable and unchanged - production-ready codec remains unaffected

### I444 Format
✗ Not enabled - I444 support remains disabled; no changes to I444 path

### OBS Dependencies
- ✗ libvmx: No changes; external library integration unchanged
- ✗ libomtnet: No changes; network transport layer unchanged

### Legacy Behavior
- When experimental BGRA mode is **disabled** (default), BGRA/BGRX formats follow legacy behavior
- RGB color format from OBS maps to VIDEO_FORMAT_BGRA internally

## Experimental BGRA Mode

### What It Does
- Validates BGRA/BGRX video format detection and codec assignment
- Logs both enabled and disabled states for diagnostic purposes
- Preserves legacy codec flag assignments (Alpha + PreMultiplied for BGRA, None for BGRX)
- Does not change video processing or output behavior

### What It Doesn't Do
- **No format conversion**: Video data is processed identically
- **No new codecs**: BGRA codec is the existing implementation
- **No network changes**: Transport layer is unaffected
- **No performance impact**: Logging-only on experimental path

## Diagnostic Logging

When enabled, the patch adds the following logs:
- `"Experimental BGRA Mode: [true|false]"` - Mode status at startup
- `"Experimental BGRA Mode enabled; using BGRA/BGRX input."` - If enabled
- `"Experimental BGRA Mode disabled; using legacy BGRA/BGRX behavior."` - If disabled
- `"Selected OMT codec [codec_id] for OBS format [format_name]"` - Final codec selection

## Build Status
✗ **Not built** - Source modifications only; build verification pending

## Testing Status
✗ **Runtime validation pending** - Code review passed; runtime testing required

## Path Forward
1. Build verification
2. Runtime testing with ExperimentalBGRA disabled (default)
3. Runtime testing with ExperimentalBGRA enabled
4. Validation of diagnostic logs
5. Decision on promotion to stable feature or rollback
