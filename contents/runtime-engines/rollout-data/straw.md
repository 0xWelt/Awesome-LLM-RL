---
name: straw
link: https://github.com/zhuzilin/straw
image: https://opengraph.githubassets.com/bacf9a61ffafdce3939184e3635b71a667c7d501eb08876c80bd3f4faa36ab59/zhuzilin/straw
---

straw is a standalone library for durable queues and packed tensor storage on a shared filesystem. The PyPI package is `straw-queue` (import name `straw`). Rust implements the storage and queue protocol, and the Python API accepts bytes, NumPy arrays, and PyTorch tensors. Writers append many records into large packs on one mount and pass references, rather than creating a file per sample. Multi-machine validation targets [JuiceFS](https://github.com/juicedata/JuiceFS); NFS and other network filesystems need their own checks of locking, visibility, and durability. In [slime](https://github.com/THUDM/slime), straw persists prompt tasks, partial rollouts, completed samples, and training batches, while [Ray](https://docs.ray.io/) carries control messages and references. straw is that queue and tensor store; JuiceFS is the filesystem it is validated on.
