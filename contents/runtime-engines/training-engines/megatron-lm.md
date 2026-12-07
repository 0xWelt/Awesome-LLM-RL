---
name: Megatron-LM
link: https://github.com/NVIDIA/Megatron-LM
image: https://opengraph.githubassets.com/7647361ec11e28f8c547eb7b409f9aff16542db3a23f5a83e8cc8b995b785ed5/NVIDIA/Megatron-LM
---

Megatron-LM is NVIDIA's reference training framework for transformer models at scale: [Megatron-Core](https://docs.nvidia.com/megatron-core/developer-guide/latest/get-started/overview.html) plus the training loop and scripts. Core is the composable library of GPU-optimized blocks, including tensor, pipeline, data, context, and expert parallelism; this entry is the reference framework in the same repository. It supports models from 2B to 462B+ parameters across thousands of GPUs with up to 47% Model FLOP Utilization, including LLaMA, GPT, DeepSeek, Qwen, Mixtral, and Mamba, with FP8 training, FlashAttention, activation checkpointing, and fault-tolerant training.
