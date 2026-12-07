---
name: Verifiers
link: https://github.com/PrimeIntellect-ai/verifiers
image: https://opengraph.githubassets.com/7cdce60200dfd258c0590b0c2bac424bfd99e15d9767489aa338716e5bc9cb53/PrimeIntellect-ai/verifiers
---

Verifiers is Prime Intellect's library for RL environments and evals. An environment pairs a taskset, a harness, and a runtime (`subprocess`, `docker`, `prime`, or custom). Harnesses include a ReAct-style bash loop, Codex, and [Terminus 2](https://github.com/harbor-framework/harbor/tree/main/src/harbor/agents/terminus_2). Model traffic goes through an interception server so traces are recorded as they happen. It integrates with the Environments Hub, [prime-rl](https://github.com/PrimeIntellect-ai/prime-rl), and [Prime Sandboxes](https://docs.primeintellect.ai/sandboxes/overview) for high-concurrency training and evaluation.
