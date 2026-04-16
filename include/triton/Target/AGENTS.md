<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# include/triton/Target

## Purpose
Headers for Triton's code-generation targets — the final step that translates MLIR LLVM dialect to an LLVM IR module which can be compiled to PTX or AMDGPU assembly.

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `LLVMIR/` | LLVM IR translation utilities: translates MLIR LLVM dialect → LLVM `Module`; handles metadata, data layout, and GPU-specific annotations |

## For AI Agents

### Working In This Directory
- The target translation is backend-agnostic at this level; GPU-specific emission (PTX, AMDGPU) happens in `third_party/nvidia/` and `third_party/amd/`.
- Headers here declare `translateTritonGPUToLLVMIR()` and similar entry points.

## Dependencies

### Internal
- `Conversion/TritonGPUToLLVM/` — the preceding lowering step

### External
- LLVM `Module`, `LLVMContext`, `Target` infrastructure

<!-- MANUAL: -->
