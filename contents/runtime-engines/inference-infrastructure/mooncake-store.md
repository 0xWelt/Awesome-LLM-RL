---
name: Mooncake Store
link: https://kvcache-ai.github.io/Mooncake/design/store/mooncake-store.html
---

Mooncake Store is the distributed KV-cache storage engine in [Mooncake](https://github.com/kvcache-ai/Mooncake). Applications `Put`, `Get`, and `Remove` immutable objects. A master service allocates replica locations and metadata, and clients copy bytes with [Transfer Engine](https://kvcache-ai.github.io/Mooncake/design/transfer-engine/), so the master stays off the data path. Replication, leases, and eviction are Store policy. [Checkpoint Engine](https://github.com/MoonshotAI/checkpoint-engine) is a different component: Mooncake's project updates call that repository the open-sourced high-performance P2P Store, and it updates inference-engine weights.
