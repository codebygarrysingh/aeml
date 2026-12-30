# Agent Experience Memory Layer (AEML)

**How did an agent solve this before, and which steps still apply?**

AEML is a domain-independent memory layer for agents that use tools. Its goal is to let an agent learn from earlier runs, even when a different model or framework performed the work.

A **trajectory** is the path an agent took through a task, including its decisions, tool calls, observations and corrections. AEML would let an agent find the useful part of that path from its current position, without reading entire session histories.

**Project status** — Design stage. This repository contains the proposal only. The SDK and benchmark are planned.

## Recovering from a timeout

An agent submits a long-running job through a tool. The request times out. A second submission could start the same job twice.

In an earlier run, the agent found the original request ID, used a separate tool to look up the job, and waited for the result. A validation script confirmed that the output matched the request.

What should a different agent do when it encounters the same timeout?

| What the agent knows now | What AEML should suggest |
| --- | --- |
| It has a request ID and a compatible lookup tool | Look up the original request before considering a retry. |
| The job is already running | Monitor that job. Skip submission and lookup. |
| The output is available | Validate it against the current request. |
| The tool cannot identify the original request | Withhold the recovery path and explain which evidence is missing. |

The lesson is to check whether a timed-out request took effect before repeating it. A new agent can apply that lesson with its own request ID and tools.

## How the memory would work

AEML would sit alongside an agent runtime. The runtime reports observable events and asks for guidance at a decision point. The agent controls execution and permissions.

```mermaid
flowchart LR
    A[Agent runtime] -->|Actions and observations| B[Execution graph]
    B -->|Compare verified runs| C[Procedural graph]
    C -->|Candidate paths| D[Applicability check]
    A -->|Current state and tools| D
    D -->|Guidance or abstention| A
```

**The execution graph records what happened.** Each run connects goals, decisions, tool calls, observed results, artifacts and checks. It preserves failed branches, parallel work, retries and handoffs between agents. An explicit plan can explain a decision. Private model reasoning is unnecessary.

**The procedural graph captures what might transfer.** Comparing runs can reveal shared dependencies, alternate routes and useful fragments inside failed attempts. Each candidate path retains links to its source runs, the conditions it requires and evidence that contradicts it. Repeated steps alone do not prove that those steps were necessary.

**The current state determines where to resume.** AEML would match a path to the agent's available capabilities, including local scripts, skills, APIs and tools exposed through the Model Context Protocol (MCP). A match requires compatible inputs, effects and permissions. A tool name alone is insufficient.

The result should be a short next step or partial workflow, with supporting evidence and a stopping condition. When evidence is missing, AEML should explain why it withheld a recommendation. New failures or changes to a tool's behavior should trigger a review of the paths that depend on it.

## First research milestone

Can a fresh agent reuse part of another agent's trajectory when the tools, environment or starting point change?

1. **Capture** the same synthetic task through two agent runtimes. Preserve call and result links using [Letta Trajectory](https://github.com/letta-ai/trajectory) and [ATIF](https://github.com/harbor-framework/atif) as interchange formats.
2. **Discover** a recovery path across independent runs. Test whether removing a step changes the verified outcome in a controlled environment.
3. **Transfer** the path to a fresh agent. Give it paired tasks with identical instructions and different observable states, including cases where following the old path would cause harm.
4. **Measure** verified completion, repeated actions, harmful advice, token use and total execution time, including the cost of building memory. Compare against no memory, a handwritten procedure and retrieval of previous runs.

The first deliverable will be a reproducible local benchmark. The core should work across industries and agent frameworks without a built-in business vocabulary. The planned license for the core, SDK and original benchmark is Apache-2.0.

## Related work

- [Experience Graphs](https://arxiv.org/abs/2606.29823) and [Procedural Graphs](https://arxiv.org/abs/2609.09153) explore how to represent execution history and guide decisions.
- [Trajectory-Informed Memory Generation](https://arxiv.org/abs/2603.10600) and [Hindsight](https://arxiv.org/abs/2512.12818) explore how to turn experience into retrievable knowledge while preserving evidence.
- [FrontierMemory](https://github.com/letta-ai/frontiermemory) evaluates whether memory from earlier trajectories helps a fresh agent complete later tasks.
