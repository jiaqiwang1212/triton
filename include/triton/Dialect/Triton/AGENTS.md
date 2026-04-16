<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# include/triton/Dialect/Triton

## Purpose
Headers for the core Triton MLIR dialect — the primary intermediate representation produced by the Python frontend. Defines all user-facing tensor operations (load, store, dot, reduce, scan, reshape, atomic, etc.) along with their types and attributes.

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `IR/` | Core IR headers: dialect, ops, types, attributes, interfaces, traits |
| `Transforms/` | Triton-level pass headers |

## Key Files in IR/

| File | Description |
|------|-------------|
| `Dialect.h` | Main dialect header; include this to use Triton dialect |
| `Types.h` | Triton types: `PointerType`, `RankedTensorType` extensions |
| `Interfaces.h` / `OpInterfaces.h` | Op interface declarations (e.g., `TritonInliningInterface`) |
| `Traits.h` | Custom op trait declarations |
| `Utility.h` | Utility functions for working with Triton ops |
| `TritonDialect.td` | TableGen dialect definition |
| `TritonOps.td` | All Triton op definitions (the authoritative source for op semantics) |
| `TritonTypes.td` | Triton type definitions |
| `TritonAttrDefs.td` | Triton attribute definitions |
| `DiscardableAttributes.h` | Attributes that can be freely discarded during optimization |

## For AI Agents

### Working In This Directory
- `TritonOps.td` is the authoritative definition of all Triton ops — consult this first when understanding op semantics.
- Generated C++ headers (from `.td` files) appear in the build directory, not here.
- `Interfaces.h` and `Traits.h` are used to implement shared behaviors across multiple ops.

## Dependencies

### External
- MLIR Op/Type/Attribute TableGen infrastructure

<!-- MANUAL: -->
