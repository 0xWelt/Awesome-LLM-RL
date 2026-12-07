---
name: Ray
link: https://docs.ray.io/
image: https://opengraph.githubassets.com/0f13572dceb1b1cd14a301e37d47a15f320b1dd72dcddc8df3e072f4d605f028/ray-project/ray
---

Ray is an open-source framework for scaling Python and machine-learning applications. Ray Core runs remote tasks and stateful actors, reserves CPU and GPU bundles with placement groups, and stores immutable objects in a per-node Plasma object store. In [slime](https://github.com/THUDM/slime), Ray schedules multi-node training and rollout processes, and the default rollout transport is the Ray object store. With [straw](https://github.com/zhuzilin/straw), Ray carries control messages and references while payload bytes stay on the shared filesystem. slime configures training tensor, pipeline, context, and expert parallelism in [Megatron-LM](https://github.com/NVIDIA/Megatron-LM); Ray allocates the workers and does not implement that model parallelism.
