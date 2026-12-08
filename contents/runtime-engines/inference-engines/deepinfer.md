---
name: DeepInfer
link: https://github.com/deepseek-ai/DeepInfer
---

DeepInfer is DeepSeek's high-performance inference framework, used for DeepSeek-V4.1-Flash production-scale serving. This open-source release focuses on offline inference. It supports NVIDIA SM100 GPUs and Huawei Ascend 950 NPUs on aarch64 hosts, with optimized kernels, Attention data parallelism and balanced context parallelism, MoE expert parallelism with expert-parallel load balancing, DSpark speculative decoding and confidence-scheduled verification, sliding-window attention bounded replay, and structured outputs (regex, JSON schema, or EBNF). It was originally built primarily on [vLLM](https://github.com/vllm-project/vllm); the acknowledgments also credit [SGLang](https://github.com/sgl-project/sglang) and TensorRT-LLM. The KV cache system and load balancing for prefill/decode disaggregation are not in this release. [deepseek-recipe](https://github.com/deepseek-ai/deepseek-recipe) converts official API protocols into DeepSeek conversations, prompts, and token IDs; the caller supplies inference, tool execution, and HTTP.
