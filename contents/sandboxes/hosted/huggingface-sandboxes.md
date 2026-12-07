---
name: Hugging Face Sandboxes
link: https://huggingface.co/docs/huggingface_hub/guides/sandbox
---

Hugging Face Sandboxes are isolated cloud machines built on HF Jobs, with command execution and file transfer from Python or the CLI. A dedicated sandbox maps one Job to one VM. SandboxPool packs many sandboxes onto shared hosts for cheaper CPU fan-out, such as RL rollouts, and isolates them with user IDs and Landlock rather than a separate VM. The docs mark the feature experimental.
