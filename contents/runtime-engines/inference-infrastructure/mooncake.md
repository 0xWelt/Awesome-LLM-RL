---
name: Mooncake
link: https://github.com/kvcache-ai/Mooncake
---

Mooncake is Moonshot's KVCache-centric platform for large-scale LLM inference and training, and the serving platform behind Kimi. It separates prefill and decode clusters and builds a disaggregated KV-cache pool from underused CPU, DRAM, and SSD in the GPU cluster. The name Mooncake means this project. Open-source components are [Transfer Engine](https://kvcache-ai.github.io/Mooncake/design/transfer-engine/) for zero-copy movement, [Mooncake Store](https://kvcache-ai.github.io/Mooncake/design/store/mooncake-store.html) for distributed KV-cache objects, and Mooncake EP / PG for fault-tolerant expert-parallel collectives. [Checkpoint Engine](https://github.com/MoonshotAI/checkpoint-engine) is a separate weight-update middleware; Mooncake's project updates describe it as the open-sourced high-performance P2P Store, a different component from Mooncake Store.
