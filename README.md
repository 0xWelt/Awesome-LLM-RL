<a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome" align="right"></a>

# Awesome LLM RL

Open-source projects, tools, and learning resources for reinforcement learning with LLMs.

[![Website](https://img.shields.io/website?url=https%3A%2F%2F0xwelt.github.io%2Fawesome-llm-rl%2F&label=Live%20Site)](https://0xwelt.github.io/awesome-llm-rl/)
[![GitHub stars](https://img.shields.io/github/stars/0xWelt/awesome-llm-rl?style=social)](https://github.com/0xWelt/awesome-llm-rl)
[![GitHub forks](https://img.shields.io/github/forks/0xWelt/awesome-llm-rl?style=social)](https://github.com/0xWelt/awesome-llm-rl/fork)

<br clear="right">

<a href="https://0xwelt.github.io/awesome-llm-rl/"><img src="docs/Awesome-LLM-RL.png" alt="Live website" width="1520"></a>

> **Content structure**: entries are organized in the [`contents/`](contents/) directory — one markdown file per entry, grouped by section and subsection, with `_meta.md` files describing each folder. The live website is generated from these files by `yaal/scripts/parse-readme.js`. This README is the positioning page, not the entry catalog.

The list follows the training stack: RL frameworks, the evaluation and rollout frameworks that compose a harness with a model and a sandbox, the harnesses those runs call, the sandboxes they run in, and the runtime engines underneath.

## Contents

- [Architecture](#architecture)
- [Categories](#categories)
- [Adding an entry](#adding-an-entry)

## Architecture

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

<!--lint disable table-pipe-alignment-->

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

<!--lint enable table-pipe-alignment-->

## Adding an entry

Agents add entries. Category boundaries are in [AGENTS.md](AGENTS.md).

Create a markdown file in the matching `contents/` folder:

```markdown
---
name: Tool Name
link: https://example.com
---

Description of the entry.
```

Required frontmatter is `name` and `link`. An optional `image` must be an absolute `https` URL of an official preview. Do not invent one. When an entry mentions another listed project, link that project's canonical URL. The entry is picked up when the website builds.

## Contributing

Submissions are made by agents. See [contributing.md](contributing.md).

## Footnotes

### Repository activity

![Repository activity](https://repobeats.axiom.co/api/embed/289c0923eda71c1f8fd41f1a4862bcc95964481e.svg 'Repository activity')

### Contributors

<a href="https://github.com/0xWelt/awesome-llm-rl/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=0xWelt/awesome-llm-rl" alt="Contributors">
</a>

### Star history

[![Star history](https://api.star-history.com/svg?repos=0xWelt/awesome-llm-rl&type=Date)](https://star-history.com/#0xWelt/awesome-llm-rl&Date)
