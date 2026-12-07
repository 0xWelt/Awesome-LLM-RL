---
name: Megatron-Core
link: https://docs.nvidia.com/megatron-core/developer-guide/latest/get-started/overview.html
image: https://opengraph.githubassets.com/7647361ec11e28f8c547eb7b409f9aff16542db3a23f5a83e8cc8b995b785ed5/NVIDIA/Megatron-LM
---

Megatron-Core is NVIDIA's composable library of GPU-optimized training blocks: transformer layers, tensor, pipeline, data, expert, and context parallelism, pipeline schedules, distributed optimizers, and FP16, BF16, and FP8 mixed precision. Custom training loops build on these blocks. [Megatron-LM](https://github.com/NVIDIA/Megatron-LM), in the same repository, is the reference framework: Core plus the training loop and scripts. Megatron Bridge is the conversion and recipe layer between Megatron checkpoints and Hugging Face, and is separate from Core.
