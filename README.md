# Awesome-LLM-RL

[![Website](https://img.shields.io/website?url=https%3A%2F%2F0xWelt.github.io%2FAwesome-LLM-RL%2F&label=Live%20Site)](https://0xWelt.github.io/Awesome-LLM-RL/)
[![GitHub stars](https://img.shields.io/github/stars/0xWelt/Awesome-LLM-RL?style=social)](https://github.com/0xWelt/Awesome-LLM-RL)
[![GitHub forks](https://img.shields.io/github/forks/0xWelt/Awesome-LLM-RL?style=social)](https://github.com/0xWelt/Awesome-LLM-RL/fork)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A Curated List of Open-Source Projects, Tools, and Learning Resources about Reinforcement Learning with LLMs.

This repository is Awesome-LLM-RL. It is maintained in English.

🌐 **Live Website**: [https://0xWelt.github.io/Awesome-LLM-RL/](https://0xWelt.github.io/Awesome-LLM-RL/)

![Awesome-LLM-RL](docs/Awesome-LLM-RL.png)

> **Content structure**: entries are organized in the [`contents/`](contents/) directory — one
> markdown file per entry, grouped by section and subsection, with `_meta.md`
> files describing each folder. The live website is generated from these files
> by `yaal/scripts/parse-readme.js`. This README is the positioning page, not the entry catalog.

[RL Frameworks](contents/rl-frameworks/) are filed flat, one file per framework. [Evaluation / Rollout Frameworks](contents/evaluation-rollout-frameworks/) and [Eval / Training Harnesses](contents/eval-training-harnesses/) are filed flat. [Sandboxes](contents/sandboxes/) has [Hosted](contents/sandboxes/hosted/), [Dual Mode](contents/sandboxes/dual-mode/), and [Self-Hosted](contents/sandboxes/self-hosted/). [Runtime Engines](contents/runtime-engines/) has [Inference Engines](contents/runtime-engines/inference-engines/), [Inference Infrastructure](contents/runtime-engines/inference-infrastructure/), [Weight Update](contents/runtime-engines/weight-update/), [Training Engines](contents/runtime-engines/training-engines/), [Distributed Runtimes](contents/runtime-engines/distributed-runtimes/), [Rollout Data](contents/runtime-engines/rollout-data/), and [Shared Filesystems](contents/runtime-engines/shared-filesystems/).

How the groups relate:

```mermaid
flowchart TB
    subgraph rl["🎯 RL Frameworks"]
        direction LR
        RF["Training and evaluation frameworks"]
    end

    subgraph ev["🧪 Evaluation / Rollout Frameworks"]
        direction LR
        EF["Compose harness, model, task, and sandbox"]
    end

    subgraph hs["🧰 Eval / Training Harnesses"]
        direction LR
        H["Lightweight agent scaffolds"]
    end

    subgraph sb["📦 Sandboxes"]
        direction LR
        S1["Hosted"]
        S2["Dual Mode"]
        S3["Self-Hosted"]
    end

    subgraph rt["⚙️ Runtime Engines"]
        direction LR
        IE["Inference Engines"]
        II["Inference Infrastructure"]
        WU["Weight Update"]
        TE["Training Engines"]
        DR["Distributed Runtimes"]
        RD["Rollout Data"]
        SF["Shared Filesystems"]
    end

    rl -->|rollouts via| ev
    rl -->|runs on| rt
    ev -->|uses| hs
    ev -->|runs in| sb
    rl -.->|may use| hs
    rl -.->|may use| sb
```

## Categories

| Category | Description | Location |
| --- | --- | --- |
| RL Frameworks | Reinforcement learning frameworks for training and evaluating LLMs. | [contents/rl-frameworks/](contents/rl-frameworks/) |
| Evaluation / Rollout Frameworks | Frameworks that compose harness, model, task/dataset, and sandbox into parallel evaluations or RL rollouts. | [contents/evaluation-rollout-frameworks/](contents/evaluation-rollout-frameworks/) |
| Eval / Training Harnesses | Lightweight agent scaffolds used as fixed or high-frequency harnesses in public benchmarks and training rollouts. | [contents/eval-training-harnesses/](contents/eval-training-harnesses/) |
| Sandboxes | Hosted, dual-mode, and self-hostable sandbox / environment platforms for agent eval and RL rollouts. | [contents/sandboxes/](contents/sandboxes/) |
| Hosted | Managed sandbox APIs without requiring you to operate the cluster first. | [contents/sandboxes/hosted/](contents/sandboxes/hosted/) |
| Dual Mode | Sandbox platforms that support both managed cloud and self-host / open-source or BYOC deployments. | [contents/sandboxes/dual-mode/](contents/sandboxes/dual-mode/) |
| Self-Hosted | Open sandbox / environment stacks you run on your own infrastructure, including frameworks paired with specific RL stacks. | [contents/sandboxes/self-hosted/](contents/sandboxes/self-hosted/) |
| Runtime Engines | Runtime engines for executing and managing LLM-based reinforcement learning systems. | [contents/runtime-engines/](contents/runtime-engines/) |
| Inference Engines | Specialized engines for efficient LLM inference during RL training and deployment. | [contents/runtime-engines/inference-engines/](contents/runtime-engines/inference-engines/) |
| Inference Infrastructure | Inference data-path infrastructure: KV-cache platforms, their transfer and storage components, and storage I/O. | [contents/runtime-engines/inference-infrastructure/](contents/runtime-engines/inference-infrastructure/) |
| Weight Update | Middleware that publishes new model weights into a running inference engine. | [contents/runtime-engines/weight-update/](contents/runtime-engines/weight-update/) |
| Training Engines | High-performance training engines and composable training libraries for RL with large language models. | [contents/runtime-engines/training-engines/](contents/runtime-engines/training-engines/) |
| Distributed Runtimes | Process, actor, and object-store runtimes that place RL training and rollout workers. | [contents/runtime-engines/distributed-runtimes/](contents/runtime-engines/distributed-runtimes/) |
| Rollout Data | Queues and packed tensor stores for rollout and training payloads. | [contents/runtime-engines/rollout-data/](contents/runtime-engines/rollout-data/) |
| Shared Filesystems | Distributed POSIX filesystems that can host a shared rollout pool. | [contents/runtime-engines/shared-filesystems/](contents/runtime-engines/shared-filesystems/) |

## Adding an entry

Create a markdown file in the matching `contents/` folder:

```markdown
---
name: Tool Name
link: https://example.com
---

Description of the entry.
```

Required frontmatter is `name` and `link`. An optional `image` must be an absolute `https` URL of an official preview. Do not invent one. Put a framework directly in `contents/rl-frameworks/`. Put a runtime entry in the matching subsection under `contents/runtime-engines/`. When an entry mentions another listed project, link that project's canonical URL.

## Repo Status

![Alt](https://repobeats.axiom.co/api/embed/289c0923eda71c1f8fd41f1a4862bcc95964481e.svg "Repobeats analytics image")

## Contributors

This project exists thanks to all the people who contribute.

<a href="https://github.com/0xWelt/Awesome-LLM-RL/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=0xWelt/Awesome-LLM-RL" />
</a>

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=0xWelt/Awesome-LLM-RL&type=Date)](https://star-history.com/#0xWelt/Awesome-LLM-RL&Date)

## License

[![Creative Commons License](http://i.creativecommons.org/l/by/4.0/88x31.png)](https://creativecommons.org/licenses/by/4.0/)

This work is licensed under a
[Creative Commons Attribution 4.0 International License](http://creativecommons.org/licenses/by/4.0/).
