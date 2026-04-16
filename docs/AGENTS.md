<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# docs

## Purpose
Documentation sources for the Triton project, covering installation, tutorials, the programming guide, backend internals, Python API reference, and community meetup materials. Built with Sphinx and published to triton-lang.org.

## Key Files

| File | Description |
|------|-------------|
| (Sphinx config at root) | Documentation is built from this directory tree |

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `_templates/` | Custom Sphinx HTML templates |
| `backend/` | Internals documentation for Triton's backend/compiler pipeline |
| `getting-started/` | Installation instructions and quickstart tutorials |
| `getting-started/tutorials/` | Supporting images (PNG diagrams) for tutorials; tutorial source code lives in `python/tutorials/` |
| `meetups/` | Slides and materials from Triton community meetups (2023–2025) |
| `programming-guide/` | In-depth programming guide (chapters 1–3: language, layout, performance) |
| `python-api/` | Auto-generated Python API reference (from docstrings) |

## For AI Agents

### Working In This Directory
- Docs are written in reStructuredText (`.rst`) or Markdown (`.md`).
- Tutorial source files live in `python/tutorials/`; only supporting images are stored under `getting-started/tutorials/`.
- Keep code examples in sync with the actual `python/triton/` API.
- Do not modify meetup slides — these are historical records.

### Testing Requirements
- Build docs with `cd docs && make html` to verify no broken references.
- Tutorials are tested as executable scripts in CI.

### Common Patterns
- Tutorial files follow the `NN-topic-name.py` numbering convention.

## Dependencies

### External
- Sphinx — documentation generator
- sphinx-gallery — for tutorial rendering

<!-- MANUAL: -->
