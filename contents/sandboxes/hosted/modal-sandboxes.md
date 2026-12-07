---
name: Modal Sandboxes
link: https://modal.com/docs/guide/sandboxes
---

Modal Sandboxes are managed, isolated containers for untrusted or LLM-generated code, controlled through Modal's SDK. SDK release notes name gVisor as the current default runtime and note that the default may change. `runtime="vm"` selects a full VM for Docker-in-sandbox and similar workloads. GPU sandboxes require gVisor.
