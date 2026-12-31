# AEML technical architecture

[Project overview](../README.md) · [Worked example](#one-recovery-across-two-runtimes) · [Decision contract](#decision-contract) · [Evaluation](#how-to-test-the-claim)

**Status** — Proposed design. The interfaces below illustrate behavior. They are subject to change as the benchmark exposes failure cases.

## Where experience fits in an agent stack

An agent can have the right documentation, the right tools and a complete history of past attempts and still repeat a costly mistake. The missing decision is often local to one step. Which earlier observation justified the action, and does equivalent evidence exist here?

AEML would sit beside the agent runtime. The runtime supplies the current goal, authorized capabilities and observations. AEML returns advice. The runtime owns planning, user approval, tool execution and enforcement of permissions.

| Component | Responsibility |
| --- | --- |
| Model and runtime | Interpret the goal, plan, decide and execute. |
| Semantic memory and context providers | Supply facts, definitions, preferences and current environment state. |
| Tools, skills, scripts and subagents | Expose the operations the runtime can perform. |
| Observability and evaluation | Capture events and verify results against independent checks. |
| AEML | Find a previously useful fragment, test its conditions against current observations and explain the recommendation. |

A checkpoint can resume a particular execution. AEML asks whether a **different execution** can reuse part of that experience. The two can work together.

## Two connected paths

```mermaid
flowchart TB
    H[Completed runs] --> I[Verify trace evidence]
    I --> E[(Execution graph)]
    E --> M[Discover and test fragments]
    M --> P[(Versioned procedures)]
    A[Current run] --> S[Identify goal and scope]
    S --> R[Bind available tools]
    R --> O[Check observations]
    O --> G[Find the next valid step]
    P --> G
    G -->|Suggest, stop or abstain| F[Agent runtime]
```

Learning runs asynchronously. A live decision reads a stable procedure version and the evidence available at that instant. If the memory store is unavailable, the host can continue under its normal policy.

### 1. Capture the execution graph

Adapters accept explicitly supplied traces or events. Target formats include [ATIF](https://github.com/harbor-framework/atif) for streaming and consolidated trajectories, [Letta Trajectory](https://github.com/letta-ai/trajectory) for normalized sessions, and a versioned mapping from [OpenTelemetry GenAI spans](https://opentelemetry.io/docs/specs/semconv/gen-ai/).

Each execution is a graph of **observed events**. Give every attempt its own identity, including retries, and keep concurrent branches distinct.

| Relationship | Example | Evidence required |
| --- | --- | --- |
| Call produced a result | A tool returned a job ID. | Matching call and result IDs. |
| An action used an earlier result | A polling script used that job ID. | An explicit binding or unambiguous data dependency. |
| An agent delegated work | A subagent validated an artifact. | Parent and child run references. |
| A check verified a claim | The output matched the requested inputs. | An independent check bound to that output and request. |

Record ordering separately from dependency. Two adjacent calls may be unrelated. Preserve unresolved links as unknown and exclude them from automatic procedure construction.

A verification record identifies the exact trace or artifact checked, its version or digest, the relevant events, the verifier and its result. A shortened transcript can help retrieval. If it omits a required observation, the recommendation needs another authoritative source for that observation. A successful tool call alone cannot establish task success.

### 2. Learn a procedural graph

The second graph contains **proposed reusable steps**. Each step describes an operation, the facts required before it, the expected effect and how to verify that effect. Edges represent dependencies, alternative branches and recovery paths. Each version points back to supporting and contradictory executions.

The first learning algorithm should be deterministic and inspectable.

1. Start at a verified goal or intermediate result. Follow observed dependencies backward to find the actions that contributed to it.
2. Replace run-specific values with typed roles such as `request_id` and `output_ref`. Keep the original values inside their source scope.
3. Find repeated fragments across independent attempts. Contrast successes with failures and recoveries to identify conditions that could explain the difference.
4. In a resettable test environment, remove a step, substitute a tool or change one condition. Check whether the outcome and required evidence still hold.
5. Promote validated fragments to a versioned catalogue. Keep unsupported patterns as candidates. A failed run can contribute a fragment only when that intermediate result has its own verification.

Two fragments can form a new candidate when the verified output of one satisfies the input requirements of the other. Test the combined path separately. A common step or a similar name does not establish that the combination works.

### 3. Select a path during execution

Retrieve candidates using the goal and capability descriptions. Lexical search is the initial baseline. Embeddings can expand candidate retrieval in a separate experiment.

At each decision point, apply the following checks in order.

1. **Scope.** Limit retrieval to experiences and evidence the caller may access. Discard suspended versions and incompatible tool or policy versions.
2. **Progress.** Find the steps already established by current observations. Respect object identity, freshness and dependencies across branches.
3. **Compatibility.** Bind the remaining step to an available capability. Check input and output types, side effects and authorization against the runtime's current declarations.
4. **Selection.** Prefer procedures with verified support under matching conditions and fewer harmful uses. Break ties using the amount of remaining work. If plausible paths require conflicting actions and the evidence cannot distinguish them, abstain.

A missing fact can justify a permitted read-only check. It cannot justify assuming the fact is true. Re-evaluate after new observations or any change to the environment.

## One recovery across two runtimes

An earlier agent submitted a job through an API. Its response timed out. The agent used a command-line lookup to find the job, monitored it and checked the result with a script.

A second agent faces a similar timeout. It can reach a status tool through MCP. An adapter declares that this tool reads the **original request ID**, returns the matching job and has no write effects. The agent can now reuse the lookup step with a new binding.

| Capability | Earlier run | Current run | What must still hold |
| --- | --- | --- | --- |
| Find the original job | CLI lookup | MCP status tool | The request ID identifies exactly one submission in the current workspace. |
| Observe progress | API poll | Runtime event stream | The event is fresh and references that job. |
| Verify completion | Validation script | Local checker | The result belongs to the request and passes the required checks. |

If a fresh event already proves that the job is running, the new agent can enter at monitoring. If the MCP tool accepts only a display name, it cannot establish identity. If the same tool name now triggers a new submission, its effects are incompatible.

This transfer requires an adapter contract. The benchmark must report the work needed to write it. A mapping that encodes the correct action for each test case would invalidate the experiment.

## Decision contract

The proposed SDK exposes four operations. The runtime can call `recall` before planning, after a tool result or when recovering from a failure.

| Operation | Input | Result |
| --- | --- | --- |
| `record` | Scoped events and independent verification records | An execution reference with duplicate events reconciled by ID. |
| `learn` | A frozen set of eligible runs | Candidate procedures and the results of validation. |
| `recall` | Current goal, observations, capabilities and scope | A short decision with its evidence or the reason for abstention. |
| `feedback` | Decision ID, action taken and verified outcome | A record of whether the advice was used and what followed. |

In the timeout example, the response could look like this. All identifiers are synthetic.

```json
{
  "decision_id": "d-42",
  "decision": "suggest",
  "procedure": "resolve-uncertain-submission@2",
  "steps": [
    {
      "capability": "lookup_by_request_id",
      "binding": "current.request_id",
      "expected_effect": "read_only"
    }
  ],
  "current_evidence": ["event-7", "capability-3"],
  "supporting_runs": ["run-12", "run-31"],
  "stop_when": "The original job is identified or the lookup is ambiguous."
}
```

- **Suggest** one next action or a short fragment. Recheck each step before use. The runtime chooses whether to follow it.
- **Stop** only when current evidence satisfies the goal's completion check.
- **Abstain** when no path has adequate support. Identify the missing evidence or incompatible capability.

The stop condition on a suggested fragment ends that fragment. It does not certify the entire task. In this example, identifying the job still leaves completion and output validation to the agent.

## Storage and lifecycle

Start with a Python library and a local SQLite database. Store events, dependency edges, verification records, procedure versions and feedback in separate tables. Use SQLite full-text search for candidate retrieval and in-memory graph traversal for the selected subgraphs. A dedicated graph service is optional.

- **Isolation.** Partition data by workspace and apply access checks before retrieval. Sharing across agents requires explicit scope. Redact sensitive arguments before persistence and keep raw logs and private reasoning out of the catalogue.
- **Trust.** Treat trace content as untrusted data. Never execute a command taken from a historical trace. A future read-only MCP interface can expose recommendations without granting tool execution rights.
- **Maintenance.** Suspend affected versions on evidence revocation, incompatible capability changes or confirmed harmful reuse. Revalidate against fresh cases before reactivation. Preserve the previous validated version for rollback only while its evidence remains valid.
- **Forgetting.** A deletion request removes the scoped source data and indexes. Follow provenance links to invalidate affected derived procedures. Rebuild them only from remaining eligible evidence.

## Where existing systems overlap

Several systems already cover parts of this design. The proposed contribution is a reproducible way to inspect when experience transfers across runtimes and when it becomes harmful. These are comparisons to run, with no performance ranking implied.

| Existing work | Capability relevant to AEML | Comparison to make |
| --- | --- | --- |
| [Mem0](https://github.com/mem0ai/mem0) and [Hindsight](https://arxiv.org/abs/2512.12818) | Persistent memory and retrieval across sessions. | Does explicit dependency structure help beyond retrieving relevant memories? |
| [LangGraph persistence](https://docs.langchain.com/oss/python/langgraph/persistence) | Checkpointing, fault recovery and shared stores. | Can a fresh run benefit without restoring an earlier runtime state? |
| [Zep Agent Skills](https://help.getzep.com/v4/agent-skills) and [IBM ALTK Evolve](https://github.com/AgentToolkit/altk-evolve) | Learned procedures and guidance from previous executions. | When is selecting a fragment more useful than supplying a complete procedure or guideline? |
| [Memorable](https://www.memorable.sh/use-case/browser) | Reuse of known workflow segments with checks for changed state. | How reliably do those checks transfer when the tool interface and runtime both change? |
| [Experience Graphs](https://arxiv.org/abs/2606.29823) and [Procedural Graphs](https://arxiv.org/abs/2609.09153) | Lineage, branching and step-level guidance. | Which graph relationships actually improve verified outcomes? |
| [ExpVoyager](https://arxiv.org/abs/2609.32630) and [Adaptive Experience Binding](https://arxiv.org/abs/2612.33228) | On-demand navigation of experience and control over its influence. | When should the agent receive advice, and when should retrieval stay silent? |

## How to test the claim

**Hypothesis.** Given the same goal, observations and tool budget, a fresh agent can complete more work per unit of effort by reusing a verified fragment from another runtime, without increasing incorrect or harmful actions.

Build an offline benchmark around task pairs. Keep the instruction identical and change one observable condition. Include a renamed but compatible tool, a familiar tool with changed effects, a completed step, a stale observation, an ambiguous identity, missing permission and an alternative valid solution.

1. Generate training runs in one runtime. Hold out entire task families and freeze the catalogue, adapter mappings and evaluation rules before testing in another runtime.
2. Compare no memory, a handwritten procedure, raw trajectory retrieval, learned guidance and the full design. Repeat with the same candidate paths but disable state checks inside the simulator to measure their contribution. Keep the model, starting state and execution limits fixed across arms.
3. Verify the final environment state, required evidence and prohibited side effects independently. Accept any valid path. Count failed attempts and timeouts.
4. Report paired differences in success, harmful actions, redundant calls, tokens and time per verified completion. Include offline learning cost, adapter effort and uncertainty by task family. Distinguish advice offered, advice followed and measured changes in outcome.

Following a suggestion alone cannot establish that it helped. Use matched runs with and without the advice. Publish failures and cases where a fixed procedure wins. If the graph adds no measurable benefit over simpler retrieval, keep the simpler approach.

The design draws on [FrontierMemory](https://github.com/letta-ai/frontiermemory) for downstream evaluation, [SkillSkepticBench](https://arxiv.org/abs/2612.23635) for paired environments and [MemUse](https://arxiv.org/abs/2611.01718) for measuring how agents use delivered memory. [Trajectory-Informed Memory Generation](https://arxiv.org/abs/2603.10600) motivates the learned guidance baseline. [Atlan's guide to trajectory evaluation](https://atlan.com/know/ai-agent/ai-agent-trajectory-evaluation/) covers checks for intermediate decisions and repeated actions.
