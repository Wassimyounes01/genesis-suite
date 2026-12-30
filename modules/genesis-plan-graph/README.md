![Plan Graph](docs/cover-v2.svg)

# genesis-plan-graph

![MIT](https://img.shields.io/badge/license-MIT-blue.svg) ![Node](https://img.shields.io/badge/node-%3E%3D20-green.svg)

See **which tasks can run together** without starting work too soon or asking two people to edit the same files. Give the planner each task’s prerequisites and the paths it can change.

**Explicit dependencies.** **Declared write ownership.** **Deterministic ready waves.**

[Use cases](#use-cases) · [How it works](#how-it-works) · [Quickstart](#quickstart) · [API](#api) · [Comparison](#comparison) · [Limitations](#limitations) · [Related components](#related-components)

## Why is the second worker still waiting?

The example has room for two workers, but only `spec` can start. Once the specification is ready, `code` becomes available. Review waits for the implementation, even if a second worker is idle.

- **Split a build** — Let one person work on documentation while another edits unrelated source files. Keep a task that owns `src/` apart from one editing `src/index.cjs`.
- **Catch a dead end** — If the draft depends on the review and the review depends on the draft, validation catches the loop before anyone waits on it.

> [!TIP]
> Run `node examples/demo.cjs` and compare `firstWave` with `afterSpec`. Follow the three `dependsOn` lists in the [plan](examples/demo.cjs).

The tool proposes ready tasks. Your scheduler starts the work and enforces the declared file boundaries.

## Let the help writer start while two app changes wait their turn

An AI project plan can assign three independent tickets to three workers. Two tickets might still overwrite the same page because their descriptions sound unrelated.

**Worked example** — Give the planner three ready tasks and room for three workers. One owns the `checkout` folder, one owns `checkout/button.css`, and the third owns `help/payment.md`. Inspect the first group. The help task can run alongside one checkout task. The other checkout edit must wait because its file sits inside the first task’s folder.

**What you gain** — Mark the first checkout task complete and request the next group. The waiting edit becomes eligible without delaying the help article.

**When to keep it simple** — One person making a small edit can work in sequence. The planner relies on declared paths and does not lock files.

<details>
<summary><strong>Technical overview</strong></summary>

`genesis-plan-graph` keeps a bounded workflow plan executable. It validates dependency references, cycles, depth, and workspace-relative ownership, then returns the dependency-ready work that fits configured capacity without overlapping writes. It describes a safe wave for the caller to run; it does not start workers or claim that a worker obeyed its declaration.

</details>

## Use cases

Use the graph for packetized code work, review stages, offline task schedulers, or any plan where several independent tasks can be offered together while dependent tasks wait. A common plan has a specification owning `spec.md`, implementation owning `src/`, and a read-only review depending on the implementation.

In a fictional documentation sprint, two workers once edited `docs/` at the same time because both tasks looked independent, leaving one change overwritten. With the graph, the ownership overlap blocks that pair while the dependency-ready wave still offers unrelated work.

Use simpler code when the plan is a single sequential command with no dependencies, parallel capacity, or shared write paths to validate.

## How it works

<picture>
  <source media="(max-width: 600px)" srcset="docs/flow-compact.svg">
  <img src="docs/flow.svg" alt="Plan workflow from node validation through dependency and ownership checks to a ready wave">
</picture>

Each node has an ID, task label, `dependsOn` IDs, and `owns` paths. Write nodes must declare at least one workspace-relative path; read-only nodes may own nothing. Paths are normalized and parent/child paths overlap, so `src/` conflicts with `src/index.cjs`. Unknown dependencies, self or duplicate dependencies, cycles, unsafe paths, excessive depth, and capacity overflow are rejected.

`validate()` returns a structural result with the topological order. `ready(completedIds, runningIds)` returns `ready`, `running`, `capacity`, and `blocked`; it skips completed or running nodes, requires all dependencies to be completed, avoids ownership overlap with active or selected nodes, and stops at capacity. The flow image follows that sequence from input validation to the dispatch decision.

## Quickstart

```sh
# Open a terminal inside the extracted project folder.
npm test
npm run demo
```

Node.js 20 or newer is required. There are no runtime dependencies, so no `npm install` is needed. The demo prints validation, the first ready wave, and the next wave after `spec` completes.

## API

```js
const { createPlanGraph } = require('./index.cjs');

const graph = createPlanGraph({
  capacity: 2,
  nodes: [
    { id: 'spec', task: 'write specification', dependsOn: [], owns: ['spec.md'] },
    { id: 'code', task: 'implement module', dependsOn: ['spec'], owns: ['src/'] },
    { id: 'review', task: 'review implementation', dependsOn: ['code'], owns: [], readOnly: true },
  ],
});

console.log(graph.validate());
console.log(graph.ready([], []).ready.map(node => node.id)); // [ 'spec' ]
console.log(graph.ready(['spec'], []).ready.map(node => node.id)); // [ 'code' ]
```

The public exports are `PlanGraph`, `createPlanGraph`, `validateGraph`, and `ownershipOverlaps`. Use `add`, `replace`, `get`, `list`, `topologicalOrder`, `validate`, and `ready` as the graph lifecycle requires. The exact node schema and bounds are in [module-manifest.json](module-manifest.json); [examples/demo.cjs](examples/demo.cjs) is runnable as-is.

## Comparison

| Scheduling need | A list of tasks or ad hoc queue | `genesis-plan-graph` |
| --- | --- | --- |
| Catch dependency mistakes early | Missing links fail later during dispatch | Unknown references and cycles fail at graph construction or validation |
| Avoid overlapping writes in a wave | Usually depends on convention | Normalized parent/child ownership paths are checked against active and selected nodes |
| Respect limited capacity | Queue policy lives elsewhere | `ready` selects at most configured capacity, including already running work |
| Explain why work waits | Often implicit | Response includes blocked IDs alongside ready and running IDs |
| Keep planning separate from execution | Queue may own worker behavior | Returns data for the caller; no process launch or worker mutation occurs |

## Limitations

The graph is in memory unless the caller serializes it. Ownership is declarative and cannot prevent an external process from writing outside the scheduler or from violating its declared paths. Capacity is a local selection limit, not a distributed lock. Read-only nodes are exempt from write ownership, so the caller still decides whether their actual behavior is read-only. The graph does not retry, persist completion, execute commands, or observe provider state. Bounds are intentional: by default there are at most 50 nodes, depth 10, and capacity 3; constructor options can set bounded alternatives.

The tests cover dependency-ready selection, disjoint ownership, cycles, missing references, unsafe paths, capacity overflow, read-only nodes, and dependency depth. Run `npm test` to verify the behavior in this checkout.

## Related components

- **genesis-task-ledger** records criterion-bound checks and reviewed artifacts.
- **genesis-task-adaptation** turns feedback into explicit revisions and rechecks.
- **genesis-context-graph** finds current source-backed attributes for a target task.
- **genesis-worker-router** applies deadlines, retries, account caps, and concurrency limits to injected providers.
- **genesis-suite** integrates the public modules.
