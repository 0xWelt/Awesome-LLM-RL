---
name: Checkpoint Engine
link: https://github.com/MoonshotAI/checkpoint-engine
image: https://opengraph.githubassets.com/a052886a2c9924243032cdb2c8fb772dc4a43806c065599a6efbbc4100783ed9/MoonshotAI/checkpoint-engine
---

Checkpoint Engine is Moonshot's middleware for in-place weight updates inside an LLM inference engine, a step in reinforcement learning. Its `ParameterServer` runs co-located with the inference engine. The default Broadcast path, from `pip install checkpoint-engine`, moves weights host-to-device, broadcasts them among Checkpoint Engine workers into a CUDA IPC buffer, and lets the inference engine reload the subset it needs. That install does not include Transfer Engine. The P2P path is for a new or recovering instance while the others keep serving: `pip install 'checkpoint-engine[p2p]'` installs `mooncake-transfer-engine` and sends weights from CPU memory on existing instances to GPUs on the new ones through [Transfer Engine](https://kvcache-ai.github.io/Mooncake/design/transfer-engine/). Mooncake's project updates call this repository the open-sourced high-performance Mooncake P2P Store. That role is separate from [Mooncake Store](https://kvcache-ai.github.io/Mooncake/design/store/mooncake-store.html), the distributed KV-cache engine in the [Mooncake](https://github.com/kvcache-ai/Mooncake) project.
