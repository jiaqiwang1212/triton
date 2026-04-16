<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# lib/Target

## Purpose
Backend-agnostic code generation: translates the MLIR LLVM dialect to an LLVM `Module` object. This is the final step before GPU-specific compilation (PTX or AMDGPU assembly), which is handled by the backend plugins in `third_party/`.

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `LLVMIR/` | MLIR → LLVM IR translation; sets GPU metadata (address spaces, calling conventions, target triple) |

## For AI Agents

### Working In This Directory
- This layer is thin — most logic delegates to MLIR's built-in `translateModuleToLLVMIR`.
- GPU-specific emission (nvptx, amdgcn) happens in `third_party/nvidia/backend/compiler.py` and `third_party/amd/backend/compiler.py`.

## Dependencies

### Internal
- `include/triton/Target/` — headers

### External
- LLVM `Module`, `LLVMContext`
- MLIR LLVM dialect translation library

<!-- MANUAL: -->
