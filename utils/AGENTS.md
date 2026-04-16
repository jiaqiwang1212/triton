<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# utils

## Purpose
Miscellaneous developer utilities for the Triton project — test infrastructure helpers and release tooling.

## Key Files

| File | Description |
|------|-------------|
| `generate-test-checks.py` | Script to auto-generate `// CHECK:` FileCheck lines from `triton-opt` output; used when adding new lit tests |
| `nightly.pypirc` | PyPI configuration for publishing nightly wheel releases to the `triton-nightly` index |

## For AI Agents

### Working In This Directory
- `generate-test-checks.py` follows the LLVM pattern: pipe `triton-opt` output through this script to seed a new test's CHECK lines.
- `nightly.pypirc` contains no secrets — it references env vars for tokens. Do not hard-code credentials.

### Testing Requirements
- No automated tests for these utilities.

## Dependencies

### External
- Python 3.x (`generate-test-checks.py`)
- `triton-opt` binary on PATH when running the check generator

<!-- MANUAL: -->
