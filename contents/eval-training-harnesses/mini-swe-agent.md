---
name: mini-SWE-agent
link: https://github.com/SWE-agent/mini-swe-agent
image: https://opengraph.githubassets.com/348c941137f6170b62bef633c8cfa00c37f63bb0cbd5810a0202a47f7e454841/SWE-agent/mini-swe-agent
---

mini-SWE-agent is a minimal bash agent from the SWE-agent team, about 100 lines in the agent class. It keeps a linear transcript and runs each action with `subprocess.run`, so the same step can be swapped for `docker exec`. It is the agent on SWE-bench's bash-only track, and Artificial Analysis uses it as the fixed harness for Terminal-Bench 4.1 and Terminal-Bench-Science. The project docs recommend it as the default choice for fine-tuning and RL, because it is less scaffold-overfit than fuller agents such as [SWE-agent](https://github.com/SWE-agent/SWE-agent).
