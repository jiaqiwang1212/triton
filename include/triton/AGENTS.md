<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# include/triton

## Purpose
Top-level public C++ headers for the Triton compiler. Organized into analyses (data-flow/alias/allocation), MLIR dialect definitions, IR-to-IR conversions, code-generation targets, and utility helpers. This is the primary include path for all Triton library consumers.

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `Analysis/` | Headers for data-flow analyses: alias analysis, shared memory allocation, axis info, memory barriers (see `Analysis/AGENTS.md`) |
| `Conversion/` | Headers for IR lowering passes: Triton→TritonGPU and TritonGPU→LLVM (see `Conversion/AGENTS.md`) |
| `Dialect/` | MLIR dialect definitions for Triton, TritonGPU, Gluon, TritonInstrument, TritonNvidiaGPU (see `Dialect/AGENTS.md`) |
| `Target/` | Code generation target headers (LLVM IR emission) (see `Target/AGENTS.md`) |
| `Tools/` | Utility headers: LinearLayout, generic swizzling, string utils, env-var access (see `Tools/AGENTS.md`) |

## For AI Agents

### Working In This Directory
- TableGen `.td` files in `Dialect/*/IR/` auto-generate C++ headers during build — do not hand-edit generated files.
- Each dialect follows the pattern: `Dialect/FooDialect/IR/` for types/ops/attrs and `Dialect/FooDialect/Transforms/` for pass headers.
- Analysis headers in `Analysis/` declare pass interfaces implemented in `lib/Analysis/`.

### Common Patterns
- Dialect headers include `Dialect.h`, `Types.h`, `Attributes.h` alongside the `.td` TableGen sources.
- Conversion headers declare `createFooToBarPass()` factory functions.

## Dependencies

### External
- LLVM/MLIR headers

<!-- MANUAL: -->
