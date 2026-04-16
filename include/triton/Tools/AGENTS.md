<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# include/triton/Tools

## Purpose
Utility headers for Triton's compiler infrastructure — primarily the LinearLayout system (the mathematical backbone of tensor layout encoding), generic swizzling helpers, and string/environment utilities.

## Key Files

| File | Description |
|------|-------------|
| `LinearLayout.h` | Core LinearLayout class: represents tensor→register/lane/warp mappings as linear maps over GF(2); used throughout TritonGPU for layout analysis and conversion |
| `LayoutUtils.h` | Higher-level layout query utilities built on top of `LinearLayout` |
| `GenericSwizzling.h` | Generic shared-memory swizzling pattern computation (bank conflict avoidance) |
| `StrUtil.h` | String formatting and printing utilities |

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `Sys/` | System-level utilities |
| `Sys/GetEnv.hpp` | `getenv`-wrapper with default-value support (used for `TRITON_*` env var feature flags) |

## For AI Agents

### Working In This Directory
- `LinearLayout` is fundamental to how TritonGPU reasons about tensor data placement in registers and shared memory. Understanding it is essential for any work on TritonGPU layout passes.
- Layout operations (composition, inversion, slicing) are defined on `LinearLayout` objects.
- `Sys/GetEnv.hpp` is the canonical way to read `TRITON_*` environment variables at runtime.

### Common Patterns
- Layout composition: `layout1 * layout2` (functional composition over GF(2) matrices).
- Swizzling patterns prevent shared memory bank conflicts for given element sizes and strides.

## Dependencies

### External
- LLVM ADT (SmallVector, DenseMap, etc.)

<!-- MANUAL: -->
