<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# include/triton/Dialect/TritonInstrument

## Purpose
Headers for the TritonInstrument MLIR dialect — a lightweight dialect for injecting profiling and tracing instrumentation into Triton kernels at the IR level. Used by the Proton profiler.

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `IR/` | Instrumentation op and type definitions |
| `Transforms/` | Instrumentation insertion pass headers |

## For AI Agents

### Working In This Directory
- TritonInstrument ops are inserted by passes in `lib/Instrumentation/` and lowered by `lib/Conversion/TritonInstrumentToLLVM/`.
- This dialect is an internal compiler detail — users interact with profiling through the Python `proton` API.

## Dependencies

### Internal
- `third_party/proton/Dialect/` — extends instrumentation for Proton-specific profiling

<!-- MANUAL: -->
