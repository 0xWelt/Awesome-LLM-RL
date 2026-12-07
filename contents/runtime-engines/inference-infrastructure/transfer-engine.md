---
name: Transfer Engine
link: https://kvcache-ai.github.io/Mooncake/design/transfer-engine/
---

Transfer Engine is the zero-copy data-movement library in [Mooncake](https://github.com/kvcache-ai/Mooncake). A segment is a contiguous DRAM, VRAM, or NVMe-oF address range, and a batch transfer reads or writes scattered ranges between segments. Transports include TCP, RDMA, NVLink, shared memory, and NVMe-oF. It moves bytes between registered memory. Which objects to keep, how many replicas to write, and what to evict are [Mooncake Store](https://kvcache-ai.github.io/Mooncake/design/store/mooncake-store.html) policy; Store calls Transfer Engine for the payload, and prefill/decode disaggregation uses it for KV transfer. [Checkpoint Engine](https://github.com/MoonshotAI/checkpoint-engine) pulls it in only with the optional P2P extra (`checkpoint-engine[p2p]`, package `mooncake-transfer-engine`). The default Broadcast install leaves it out.
