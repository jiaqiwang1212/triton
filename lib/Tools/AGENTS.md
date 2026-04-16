<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# lib/Tools

## Purpose
Implementation of Triton's layout utility library — the `LinearLayout` class and related helpers that form the mathematical foundation for reasoning about how tensor elements are distributed across GPU registers, lanes, warps, and shared memory.

## For AI Agents

### Working In This Directory
- `LinearLayout` represents tensor→hardware mappings as matrices over GF(2) (binary linear algebra).
- Operations: compose, invert, slice, broadcast, and query which elements map to which threads.
- This is foundational infrastructure used throughout `lib/Dialect/TritonGPU/` — changes here have wide impact.
- Unit tested in `unittest/Tools/`.

### Testing Requirements
- C++ unit tests: `unittest/Tools/`
- Indirectly tested by TritonGPU dialect tests

## Dependencies

### Internal
- `include/triton/Tools/` — headers

<!-- MANUAL: -->
