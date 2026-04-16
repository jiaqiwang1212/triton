<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# include

## Purpose
Public C++ header files for the Triton compiler library. Organized to mirror the MLIR convention: analyses, dialect definitions (types/ops/attributes via TableGen), conversions, codegen targets, and utility headers. All headers are under the `triton/` namespace prefix.

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `triton/` | Root namespace; all public headers (see `triton/AGENTS.md`) |

## For AI Agents

### Working In This Directory
- All headers live under `include/triton/` — no direct files at this level.
- Headers use `#pragma once` or include guards following LLVM convention.

## Dependencies

### External
- LLVM/MLIR headers (found via `cmake/FindLLVM.cmake`)

<!-- MANUAL: -->
