---
name: Megatron-Core
link: https://docs.nvidia.com/megatron-core/developer-guide/latest/get-started/overview.html
---

Megatron-Core is NVIDIA's composable library of GPU-optimized training blocks: transformer layers, tensor, pipeline, data, expert, and context parallelism, pipeline schedules, distributed optimizers, and FP16, BF16, and FP8 mixed precision. Custom training loops build on these blocks. [Megatron-LM](https://github.com/NVIDIA/Megatron-LM), in the same repository, is the reference framework: Core plus the training loop and scripts. Megatron Bridge is the conversion and recipe layer between Megatron checkpoints and Hugging Face, and is separate from Core.
