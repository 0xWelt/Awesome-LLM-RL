---
name: sunabako
link: https://github.com/zhuzilin/sunabako
image: https://opengraph.githubassets.com/3c07b314a82ef059d1877496e951a829ff24a17c58ff4ab2d2d08bf5b4bcb53c/zhuzilin/sunabako
---

sunabako runs Linux sandboxes inside an existing outer container, without Docker-in-Docker, with a Rust runtime and a Python SDK (`Sandbox.create`, commands, and files). The mount-free path isolates with PRoot, user namespaces, Landlock, and cgroups; a native runtime is also available. Production startup requires a hard aggregate cgroup memory limit. The coding-agent example in [slime](https://github.com/THUDM/slime) defaults to this provider.
