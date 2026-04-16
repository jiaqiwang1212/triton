<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# lib/Instrumentation

## Purpose
Compiler instrumentation pass implementations that inject profiling and tracing hooks into Triton kernels. Works in conjunction with the `TritonInstrument` dialect and the Proton profiling backend in `third_party/proton/`.

## For AI Agents

### Working In This Directory
- Instrumentation passes insert `triton_instrument.*` ops into the kernel IR.
- These ops are later lowered to actual device-side profiling calls by `lib/Conversion/TritonInstrumentToLLVM/`.
- Disabled by default; enabled via `TRITON_*` env vars or compiler flags.

### Testing Requirements
- FileCheck tests: `test/lib/Instrumentation/`

## Dependencies

### Internal
- `include/triton/Dialect/TritonInstrument/` — dialect headers
- `third_party/proton/` — the profiling runtime

<!-- MANUAL: -->
