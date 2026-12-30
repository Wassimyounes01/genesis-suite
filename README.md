![Genesis Suite](docs/efficiency-cover.svg)

# Genesis Suite

Genesis Suite connects **planning, execution and review** across related AI tasks. See which version passed and what needs another check after a change. The 21 components include five optional tools for drafting and measurement. You choose which ones to connect.

**CommonJS · Built-in modules only · Node.js 22.23.2 / 24.14.0 · MIT**

## Choose a project

**[Browse 46 tools by goal](TOOLS.md)** · **[Download just one of the 21 components](COMPONENTS.md)** · [Four practical comparisons](WORKFLOWS.md) · [Find a previous repository](MIGRATION.md)

| What went wrong? | Where to start | What to look for |
| --- | --- | --- |
| A team approved a file, then somebody edited it. | [Evidence Collector](modules/genesis-evidence-collector) | The test, review and current file must agree on the version. |
| An apparently faster AI answer needed a retry. | [Routing Metrics](modules/genesis-routing-metrics) | Compare the whole run including the failed attempt. |
| A shorter prompt lost a crucial fact. | [Paired Experiments](modules/genesis-paired-experiments) | Compare the same cases and inspect each regression. |
| A shared file changed just before release. | [Change Impact](modules/genesis-change-impact) | Identify the dependent checks worth repeating. |

**Keep your usual chat for a quick answer.** This suite helps when several people or programs need to agree about the version, the evidence and the decision. The components work separately. If you have the full checkout, you already have all 21.

## What happens when the first draft changes?

In the offline demo, a worker creates a JSON file with `schema` set to `1`. Feedback calls for a fresh version with the same format. The suite checks the revision again, then offers that format as a reference for a second file.

- **Revise a deliverable** — Capture a changed requirement while work is in progress. See which checks must run again before you accept the new file.
- **Share a convention** — Save a useful detail from a reviewed file so another task can find the original source and apply the same rule.

> [!TIP]
> Run `node examples/demo.cjs` and compare `first`, `adapted` and `dependent` in the output. The [demo](examples/demo.cjs) supplies its own worker and reviewer.

The demo runs locally with simulated responses. For real work you supply the worker, the reviewer and the checks that define success.

## Which export did the reviewer actually approve?

In a chat, “looks good” may refer to the file from three messages ago. A second contributor can still be building a chart from the old column names.

**Worked example** — Imagine a shop changing an order export from dollars to integer cents. Give one task the export and a dependent task the chart. Supply a check that a $12.50 order becomes `1250`. Replace the export with a fresh revision, rerun the check and obtain a separate review of those exact bytes. Only then use the approved convention in the chart.

**What you gain** — Try changing `1250` to `12.5`. A JSON parser alone accepts both. A useful test rejects the second value. Inspect the current file and review record together before shipping.

**When to keep it simple** — For a one-off conversion a calculator is quicker. The suite coordinates the checks you supply. It cannot infer what the amount means.

## Run the local examples

```sh
npm test
npm run demo
node examples/efficiency-controls.cjs
npm run verify
```

```js
const { createGenesis, modules } = require('./');
const candidate = modules.constraintCompiler.compileConstraints({taskType:'source-review',effects:['source-read']});
```

## Five additional controls

| API | Use case |
| --- | --- |
| [`modules.taskContext`](modules/genesis-task-context) | Bounded source reviews, isolated workers and precise code investigation. |
| [`modules.constraintCompiler`](modules/genesis-constraint-compiler) | Teaching a worker a narrow invariant and its counterexample before a review. |
| [`modules.verifiedReuse`](modules/genesis-verified-reuse) | Avoiding repeated read-only draft work when contracts and source bytes match. |
| [`modules.pairedExperiments`](modules/genesis-paired-experiments) | Preregistered baseline/candidate diagnostics with held-out cases and explicit rubrics. |
| [`modules.batchDrafts`](modules/genesis-batch-drafts) | Two to four static source-review drafts on the same declared worker configuration. |

```mermaid
flowchart LR
 A[Explicit task contract] --> B[Filtered numbered context]
 B --> C[Independent draft or batch]
 C --> D[Fresh evidence and review]
 D --> E[Matched diagnostic measurements]
```

## Source and downloads

[Component finder and standalone ZIPs](COMPONENTS.md) · [Browse the source folders](modules) · [Migration guide](MIGRATION.md)

The [task workflow](GENESIS.md) explains proportional planning, focused context, draft reuse, batching and measured adaptation. The [API guide](docs/API.md) documents the integrated runner and all five additional API interfaces. These additions remain explicit host integrations. [modules-lock.json](modules-lock.json) binds all twenty-one component inventories; [FILES.json](FILES.json) binds this complete release. [Verification](VERIFICATION.md) records the release heads, local counts and completed CI scope.

## Limits

Synthetic demos and regression fixtures do not establish doubled quality or a general token/cost reduction. Preserve unknown usage, failed attempts, stale artifacts and required independent review. Source filtering is heuristic; caller-owned trees and trusted records remain necessary. No network publication, provider execution, model-weight training or automatic promotion occurs when importing these modules.

Reuse under the [MIT license](LICENSE). All included files are locally reviewable. Integrate only the controls that fit your task.
