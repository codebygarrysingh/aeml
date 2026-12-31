# Agent Experience Memory Layer (AEML)

**What worked before, and which steps still apply?**

AEML is a proposed open-source memory layer for agents that use tools. Its goal is to help an agent pick up a useful part of a previous run, even when another agent did the work with a different model, framework or set of tools.

[Technical architecture](docs/architecture.md) · [Worked example](docs/architecture.md#one-recovery-across-two-runtimes) · [Related systems](docs/architecture.md#where-existing-systems-overlap) · [Benchmark design](docs/architecture.md#how-to-test-the-claim)

> **Design stage.** This repository contains the proposal. The first planned deliverable is a reproducible local benchmark. There is no SDK to install or performance result to report yet.

## The problem

A tool request times out after an agent submits a job. Did the service reject it, or did the response get lost? Retrying could start a second job.

An earlier agent solved this by looking up the original request, waiting for the job and validating its output. The useful lesson is **how to resolve an uncertain outcome before repeating an action**. A new agent may already be halfway through that procedure.

| What the new agent can establish | What AEML should recommend |
| --- | --- |
| It has the request ID and an authorized status lookup | Check whether the service accepted that request. |
| A fresh observation shows the job is running | Monitor the existing job. Skip submission and the initial lookup. |
| The output is ready and belongs to this request | Validate it against the current task. |
| The output has passed the required checks | Stop. The goal is satisfied. |
| The only available tool searches by a non-unique job name | Withhold the procedure. The result could belong to another request. |

A transcript preserves the investigation, including its dead ends. A reusable skill can describe the recovery. The open question is whether an agent can reliably find **where to enter that recovery** using the evidence it has right now.

## How AEML would work

A **trajectory** records how an agent pursued a goal through decisions, actions, observations and corrections. AEML would keep two linked views of those trajectories.

```mermaid
flowchart TD
    R[Agent runtime] -->|Events and outcomes| E[Execution graph]
    E -->|Compare runs and test fragments| P[Procedural graph]
    P -->|Candidate paths| C[Check applicability]
    R -->|Goal, observations and tools| C
    C -->|Next step, stop or abstain| R
```

- **Execution graph.** Preserve what happened in each run, including which results fed later actions, what failed and which checks established success.
- **Procedural graph.** Connect reusable steps and alternative paths to the runs that support or contradict them. A useful recovery can come from a run that ultimately failed.
- **At a decision point.** Match the current state to a path, check the available tools and permissions, and return a short recommendation with evidence and a stopping condition. The agent decides whether to act.

The core would work with capabilities exposed through APIs, scripts, skills, subagents or the Model Context Protocol (MCP). Integrations describe what a capability accepts and what it can change. The core needs no industry-specific vocabulary.

## Why build another memory layer?

[Zep Agent Skills](https://help.getzep.com/v4/agent-skills) already learns versioned procedures from verified runs. [Memorable](https://www.memorable.sh/) already connects workflows and checks when steps apply. Research on [Procedural Graphs](https://arxiv.org/abs/2609.09153) already explores step-level guidance.

AEML's proposed contribution is an open way to **test and inspect transfer across runtimes**. Can a fresh agent reuse a fragment with different tools, show why the evidence supports it, and recognize when the same advice would cause harm?

The [first experiment](docs/architecture.md#how-to-test-the-claim) will compare that approach with a handwritten procedure, retrieved traces, learned guidance and an agent with no experience memory. It will count failures and the cost of learning alongside any savings. For a stable task with a reliable script, the script may win.

## Project direction

1. Publish a local benchmark with paired tasks that share instructions but require different next actions.
2. Build a reference implementation with a Python SDK, local storage and inspectable recommendations.
3. Test portability with a second runtime and a read-only MCP interface.

The planned license for the core, SDK and original benchmark is Apache-2.0.

**Contributing now** — A useful [issue](https://github.com/codebygarrysingh/aeml/issues) describes two situations where the same instruction should lead to different actions. Include the observable difference and a way to verify the outcome. Use synthetic examples and omit private traces, credentials and customer data.
