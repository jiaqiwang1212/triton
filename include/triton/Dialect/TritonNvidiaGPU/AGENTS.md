<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-16 | Updated: 2026-04-16 -->

# include/triton/Dialect/TritonNvidiaGPU

## Purpose
Headers for the TritonNvidiaGPU MLIR dialect — NVIDIA-specific GPU extensions for Hopper and Ampere hardware. Provides ops for Tensor Memory Accelerator (TMA), Hopper warp group MMA (`wgmma`), and other NVIDIA-specific features that are not expressible in generic TritonGPU.

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `IR/` | TritonNvidiaGPU op and attribute definitions |
| `Transforms/` | NVIDIA-specific optimization pass headers |

## For AI Agents

### Working In This Directory
- TritonNvidiaGPU ops correspond to NVIDIA PTX intrinsics and hardware features (H100/A100 specific).
- The NVGPU dialect in `third_party/nvidia/` is more closely tied to PTX-level ops; TritonNvidiaGPU sits at a higher abstraction.
- Hopper-specific passes (wgmma scheduling, TMA pipelining) use these ops.

## Dependencies

### Internal
- `Dialect/TritonGPU/` — base GPU dialect

### External
- NVIDIA Hopper/Ampere PTX semantics

<!-- MANUAL: -->
