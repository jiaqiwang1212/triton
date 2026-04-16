<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# python/triton/experimental/gluon

## Purpose
The Gluon warp-level programming model. Gluon extends Triton with explicit warp-level tiling and asynchronous data-movement primitives, enabling fine-grained control for implementing algorithms like FlashAttention that require explicit producer/consumer warp coordination.

## Key Files

| File | Description |
|------|-------------|
| `__init__.py` | Exports Gluon public API: `jit`, `autotune`, language module |
| `_compiler.py` | Gluon-specific compilation pipeline (extends Triton compiler with Gluon dialect passes) |
| `_runtime.py` | Gluon JIT runtime (wraps Triton runtime with Gluon-specific kernel launch) |

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `language/` | Gluon DSL: warp-level layouts, async memory ops, hardware-specific primitives |
| `language/amd/` | AMD-specific Gluon language extensions |
| `language/amd/cdna3/` | CDNA3 (MI300) specific ops |
| `language/amd/cdna4/` | CDNA4 specific ops |
| `language/amd/gfx1250/` | GFX1250 specific ops |
| `language/amd/rdna3/` | RDNA3 specific ops |
| `language/amd/rdna4/` | RDNA4 specific ops |
| `language/extra/` | Extra language utilities |
| `language/nvidia/` | NVIDIA-specific Gluon language extensions |
| `language/nvidia/ampere/` | Ampere (A100) specific ops |
| `language/nvidia/blackwell/` | Blackwell (B100/B200) specific ops |
| `language/nvidia/hopper/` | Hopper (H100) specific ops (wgmma, TMA, warp specialization) |
| `amd/` | AMD Gluon runtime helpers |
| `nvidia/` | NVIDIA Gluon runtime helpers |

## For AI Agents

### Working In This Directory
- Gluon uses the `Gluon` MLIR dialect defined in `include/triton/Dialect/Gluon/` and `lib/Dialect/Gluon/`.
- Hardware-specific ops (e.g., `gluon.nvidia.hopper.wgmma`) map directly to hardware intrinsics.
- When adding Hopper-specific features, look at `language/nvidia/hopper/` and `third_party/nvidia/hopper/`.
- AMD support mirrors NVIDIA structure under `language/amd/` and `third_party/amd/`.

### Testing Requirements
- `python/test/gluon/` for Gluon-specific Python tests
- `test/Gluon/` for MLIR FileCheck tests

## Dependencies

### Internal
- `include/triton/Dialect/Gluon/` — Gluon MLIR dialect
- `third_party/nvidia/hopper/` — Hopper-specific C++ transforms
- `third_party/amd/` — AMD-specific transforms

<!-- MANUAL: -->
