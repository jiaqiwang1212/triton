<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# include/triton/Conversion

## Purpose
Headers for Triton's IR-lowering conversion passes. Two major lowering steps: (1) Triton dialect → TritonGPU dialect (layout assignment), and (2) TritonGPU dialect → LLVM IR (code generation).

## Key Files

| File | Description |
|------|-------------|
| `MLIRTypes.h` | Type translation utilities between Triton types and LLVM/MLIR types |

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `TritonGPUToLLVM/` | Headers for lowering TritonGPU ops to LLVM dialect (final GPU code-gen step) |
| `TritonToTritonGPU/` | Headers for lowering Triton dialect ops to TritonGPU dialect (layout assignment step) |

## For AI Agents

### Working In This Directory
- `TritonToTritonGPU/` pass assigns tensor layout encodings (blocked, sliced, dot-operand, etc.) to every value.
- `TritonGPUToLLVM/` pass generates the actual PTX-compatible LLVM IR with shared memory, warp-level ops, etc.
- Backend-specific lowering for NVIDIA/AMD lives in `third_party/nvidia/` and `third_party/amd/`.

### Common Patterns
- Conversion pass headers declare `createTritonXToYPass()` factory functions.
- Pattern rewriters are used extensively for op-by-op lowering.

## Dependencies

### Internal
- `Dialect/Triton/IR/` and `Dialect/TritonGPU/IR/` — source/target dialect types
- `Analysis/` — used by some lowering patterns

### External
- MLIR conversion framework (`mlir::ConversionPattern`, `mlir::DialectConversion`)

<!-- MANUAL: -->
