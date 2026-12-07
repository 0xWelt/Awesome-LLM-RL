---
name: MFlashKV
link: https://github.com/MiniMax-AI/MFlashKV
image: https://opengraph.githubassets.com/cc34a13cd1f2e020bc87528adf285e1ac920b42d40f5d26a707cac99a327b3e2/MiniMax-AI/MFlashKV
---

MFlashKV is MiniMax's MIT-licensed IoLink transfer library and Linux kernel module that lets accelerator kernels read and write 4 KiB blocks directly on NVMe SSDs for KV cache. CUDA on Hopper and newer GPUs drives a RoCEv2 queue pair through DOCA GPUNetIO, and Ascend 950 AIV drives a local UDMA queue; a target module on the SSD host owns the NVMe controller and exports its queues. On one MiniMax-M4 replay, the [paper](https://github.com/MiniMax-AI/MFlashKV/blob/main/docs/MFlashKV-MiniMax.pdf) reports about 1.39× the output throughput of an all-HBM cache under a 25 ms median TPOT constraint.
