<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# include/triton/Dialect/TritonGPU

## Purpose
Headers for the TritonGPU MLIR dialect — the GPU-aware intermediate representation used after layout assignment. All tensor values carry layout encoding attributes that specify how data is distributed across GPU threads, warps, and shared memory.

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `IR/` | Core IR headers: dialect, ops, layout encoding attributes, types, interfaces |
| `Transforms/` | TritonGPU optimization pass headers |

## Key Files in IR/

| File | Description |
|------|-------------|
| `Dialect.h` | Main TritonGPU dialect header |
| `Attributes.h` | Layout encoding attribute declarations (Blocked, Sliced, DotOperand, SharedMemory, etc.) |
| `Types.h` | TritonGPU-specific types |
| `LinearLayoutConversions.h` | Utilities for converting layout encodings to/from `LinearLayout` |
| `TritonGPUInterfaces.h` | TritonGPU op interface declarations |
| `Traits.h` | Custom TritonGPU op traits |
| `CTAEncodingAttr.h` | CTA (Cooperative Thread Array) encoding attribute |
| `TritonGPUAttrDefs.td` | Layout encoding attribute TableGen definitions |
| `TritonGPUAttrBase.td` | Base classes for layout encoding attributes |
| `TritonGPUAttrImpls.td` | Implementation hooks for layout encoding attributes |
| `TritonGPUTypeInterfaces.td` | TritonGPU type interface TableGen definitions |
| `TritonGPUTypes.td` | TritonGPU type TableGen definitions |
| `TritonGPUDialect.td` | TritonGPU dialect TableGen definition |
| `TritonGPUOpInterfaces.td` | Op interface TableGen definitions |
| `TritonGPUOps.td` | TritonGPU op definitions (convert_layout, async_copy, etc.) |
| `CTAEncodingAttr.td` | CTA encoding attribute TableGen definition |

## For AI Agents

### Working In This Directory
- `Attributes.h` and `TritonGPUAttrDefs.td` define the layout encoding system — the core of TritonGPU's design.
- `LinearLayoutConversions.h` bridges the TableGen attribute system and the `LinearLayout` math in `Tools/`.
- When adding a new encoding, update both `TritonGPUAttrDefs.td` and `LinearLayoutConversions.h`.

### Common Patterns
- Every `tt.func` argument and result in TritonGPU IR carries an encoding attribute.
- `#triton_gpu.blocked<{...}>` is the most common encoding for regular tiled loops.

## Dependencies

### Internal
- `include/triton/Tools/LinearLayout.h` — mathematical foundation for layouts

<!-- MANUAL: -->
