<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# include/triton/Dialect/Gluon

## Purpose
Headers for the Gluon MLIR dialect — an experimental warp-level programming model that extends Triton with explicit control over data movement and compute at warp granularity. Enables algorithms like FlashAttention to express producer/consumer warp coordination directly in the IR.

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `IR/` | Gluon op, type, and attribute definitions |
| `Transforms/` | Gluon optimization and lowering pass headers |

## For AI Agents

### Working In This Directory
- Gluon is experimental — APIs may change.
- The Python frontend for Gluon is in `python/triton/experimental/gluon/`.
- Gluon ops represent warp-level tiling operations that compile down to TritonGPU ops.

## Dependencies

### Internal
- `Dialect/TritonGPU/` — target dialect for Gluon lowering

<!-- MANUAL: -->
