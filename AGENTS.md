<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# triton

## Purpose
Triton is a language and compiler for writing highly efficient custom Deep-Learning primitives targeting GPUs. It provides an open-source environment to write fast GPU kernels at higher productivity than CUDA while retaining flexibility beyond other DSLs. The project is built on MLIR/LLVM and implements a full compiler pipeline from a Python-embedded DSL down to GPU machine code for NVIDIA and AMD GPUs.

## Key Files

| File | Description |
|------|-------------|
| `CMakeLists.txt` | Top-level CMake build configuration for the C++/MLIR components |
| `setup.py` | Python package build script integrating C++ extensions |
| `pyproject.toml` | Python packaging metadata and build-system requirements |
| `Makefile` | Convenience targets for common developer workflows (build, test, dev-install-llvm) |
| `README.md` | Project overview, installation instructions, and quick-start guide |
| `CONTRIBUTING.md` | Contribution guidelines and development workflow |
| `RELEASE.md` | Release notes and changelog |
| `MANIFEST.in` | Files to include in Python source distributions |

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `bin/` | C++ driver binaries: `triton-opt`, `triton-llvm-opt`, `triton-lsp`, `triton-reduce`, `triton-tensor-layout` (see `bin/AGENTS.md`) |
| `cmake/` | CMake modules and LLVM version/hash configuration (see `cmake/AGENTS.md`) |
| `docs/` | Documentation sources: tutorials, programming guides, backend docs, meetup slides (see `docs/AGENTS.md`) |
| `include/` | Public C++ header files for all MLIR dialects, analyses, conversions, and tools (see `include/AGENTS.md`) |
| `lib/` | C++ implementation of dialects, analyses, conversions, and code-gen targets (see `lib/AGENTS.md`) |
| `python/` | Python frontend: `triton` package, kernels library, tests, tutorials, examples (see `python/AGENTS.md`) |
| `scripts/` | Developer utility scripts (LLVM build helper) (see `scripts/AGENTS.md`) |
| `test/` | MLIR FileCheck regression tests for dialects, analyses, and conversions (see `test/AGENTS.md`) |
| `third_party/` | Backend-specific extensions: `nvidia/`, `amd/`, `proton/`, `f2reduce/` (see `third_party/AGENTS.md`) |
| `unittest/` | C++ unit tests for analyses, dialects, and tools (see `unittest/AGENTS.md`) |
| `utils/` | Developer utilities: test-check generator and PyPI release config (see `utils/AGENTS.md`) |

## For AI Agents

### Working In This Directory
- The C++ build uses CMake; Python packaging uses `setup.py`/`pyproject.toml`. Do not mix the two.
- LLVM version is pinned in `cmake/llvm-hash.txt` and `cmake/json-version.txt` — never update these manually.
- Root `Makefile` targets: `make dev-install` (editable install), `make all` (incremental C++ build), `make test` (run lit + C++ + Python tests), `make dev-install-llvm` (build custom LLVM).
- Use `uv run pytest` for Python tests; use `lit` for MLIR FileCheck tests.
- Backend-specific code lives in `third_party/nvidia/` and `third_party/amd/`, not in the core `lib/` tree.

### Testing Requirements
- Python tests: `uv run pytest python/test/`
- MLIR FileCheck tests: `lit test/` (requires a built binary in `build/`)
- C++ unit tests: `ctest` from the build directory

### Common Patterns
- MLIR dialect definitions use `.td` TableGen files in `include/triton/Dialect/*/IR/`
- Dialect implementations are in matching `lib/Dialect/*/` paths
- Each dialect follows the pattern: `IR/` (types, ops, attrs) + `Transforms/` (optimization passes)
- Python-facing APIs are in `python/triton/`; C extension bindings are in `python/triton/_C/`

## Dependencies

### External
- LLVM/MLIR — core compiler infrastructure (pinned version in `cmake/llvm-hash.txt`)
- Python ≥3.10 — frontend language
- pybind11 — Python/C++ bindings
- CMake ≥3.18 — build system

<!-- MANUAL: -->
