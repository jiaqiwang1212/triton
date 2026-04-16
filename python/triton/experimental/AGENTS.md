<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# python/triton/experimental

## Purpose
Experimental Triton features not yet part of the stable public API. Currently contains Gluon — a warp-level programming model that gives users explicit control over data movement and compute tiling at the warp granularity.

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `gluon/` | Gluon warp-level programming model: compiler, runtime, and language extensions (see `gluon/AGENTS.md`) |

## For AI Agents

### Working In This Directory
- Features here are unstable — APIs may change without notice.
- Do not promote experimental features into `triton/` proper without a design review.
- Gluon is imported as `from triton.experimental import gluon` or `import triton.experimental.gluon`.

<!-- MANUAL: -->
