---
name: JuiceFS
link: https://github.com/juicedata/JuiceFS
---

JuiceFS is an open-source distributed POSIX filesystem (Apache-2.0). It splits file data into chunks on object storage such as Amazon S3 and keeps metadata in a separate engine such as Redis, MySQL, TiKV, or SQLite, so many hosts can mount the same volume. It is its own product, independent of slime and straw. On the [slime](https://github.com/THUDM/slime) rollout path it is the shared-storage target [straw](https://github.com/zhuzilin/straw) documents: every node mounts one pool at the same absolute path, and straw's queue and packed tensors live on that mount.
