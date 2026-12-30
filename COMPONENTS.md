# Pick one component

**You can use any of these 21 tools on its own.** Open a worked example below to see the inputs, the expected result and the trade-off. For one tool, download its ZIP and open a terminal inside the extracted package folder. If you already have Genesis Suite, go to `modules/<component-name>` instead. Both paths use the same implementation.

Use Node.js 22.23.2 or 24.14.0. The examples use built-in libraries. Run these commands from the individual component's folder.

```sh
npm test
npm run demo
```

**Try this first.** If you want to know why a request felt slow, take Routing Metrics. A 900 ms failure followed by a 400 ms success costs 1,300 ms in sequence. If you want to decide whether to ship a faster prompt, use Paired Experiments and check which answers got worse.

[All downloads and SHA-256 checksums](../../../releases/tag/standalone-2026.12) · [See four longer comparisons](WORKFLOWS.md) · [Use the full suite](README.md)

## Plan a task

| Open a worked example | Tool | Download |
| --- | --- | --- |
| [Give two data imports the same definition of done](modules/genesis-prompt-kit/README.md) | **Prompt Kit** | [ZIP](../../../releases/download/standalone-2026.12/genesis-prompt-kit.zip) |
| [Catch the green build that ran zero tests](modules/genesis-constraint-compiler/README.md) | **Constraint Compiler** | [ZIP](../../../releases/download/standalone-2026.12/genesis-constraint-compiler.zip) |
| [Let the help writer start while two app changes wait their turn](modules/genesis-plan-graph/README.md) | **Plan Graph** | [ZIP](../../../releases/download/standalone-2026.12/genesis-plan-graph.zip) |
| [Recheck the shipping threshold after a last-minute policy change](modules/genesis-task-adaptation/README.md) | **Task Adaptation** | [ZIP](../../../releases/download/standalone-2026.12/genesis-task-adaptation.zip) |
| [Handle a cut-off answer without forwarding half a result](modules/genesis-worker-router/README.md) | **Worker Router** | [ZIP](../../../releases/download/standalone-2026.12/genesis-worker-router.zip) |

## Find and share evidence

| Open a worked example | Tool | Download |
| --- | --- | --- |
| [Plan a handoff across two projects that share a folder layout](modules/genesis-repo-atlas/README.md) | **Repo Atlas** | [ZIP](../../../releases/download/standalone-2026.12/genesis-repo-atlas.zip) |
| [Find the right timeout in a file with two similar settings](modules/genesis-task-context/README.md) | **Task Context** | [ZIP](../../../releases/download/standalone-2026.12/genesis-task-context.zip) |
| [Hand over the rule and its tests together](modules/genesis-source-packets/README.md) | **Source Packets** | [ZIP](../../../releases/download/standalone-2026.12/genesis-source-packets.zip) |
| [Bring a useful charting lesson into a different report](modules/genesis-context-graph/README.md) | **Context Graph** | [ZIP](../../../releases/download/standalone-2026.12/genesis-context-graph.zip) |
| [Collect two references without letting a background job run through the day](modules/genesis-night-research/README.md) | **Night Research** | [ZIP](../../../releases/download/standalone-2026.12/genesis-night-research.zip) |

## Review a revision

| Open a worked example | Tool | Download |
| --- | --- | --- |
| [Keep a second objection visible after the first one is resolved](modules/genesis-review-gate/README.md) | **Review Gate** | [ZIP](../../../releases/download/standalone-2026.12/genesis-review-gate.zip) |
| [Check a translation handoff before the file goes to print](modules/genesis-evidence-collector/README.md) | **Evidence Collector** | [ZIP](../../../releases/download/standalone-2026.12/genesis-evidence-collector.zip) |
| [Keep a retried status update from counting the same task twice](modules/genesis-task-ledger/README.md) | **Task Ledger** | [ZIP](../../../releases/download/standalone-2026.12/genesis-task-ledger.zip) |
| [Find the download affected by a date format change](modules/genesis-change-impact/README.md) | **Change Impact** | [ZIP](../../../releases/download/standalone-2026.12/genesis-change-impact.zip) |
| [Prove a weekend booking bug stayed fixed](modules/genesis-regression-memory/README.md) | **Regression Memory** | [ZIP](../../../releases/download/standalone-2026.12/genesis-regression-memory.zip) |
| [Remove an internal campaign name from a public starter kit](modules/genesis-release-integrity/README.md) | **Release Integrity** | [ZIP](../../../releases/download/standalone-2026.12/genesis-release-integrity.zip) |

## Compare alternatives

| Open a worked example | Tool | Download |
| --- | --- | --- |
| [Compare the wait for a finished image description](modules/genesis-routing-metrics/README.md) | **Routing Metrics** | [ZIP](../../../releases/download/standalone-2026.12/genesis-routing-metrics.zip) |
| [See what a cheaper receipt parser quietly loses](modules/genesis-paired-experiments/README.md) | **Paired Experiments** | [ZIP](../../../releases/download/standalone-2026.12/genesis-paired-experiments.zip) |
| [Reuse a product summary only while the writing rules still match](modules/genesis-verified-reuse/README.md) | **Verified Reuse** | [ZIP](../../../releases/download/standalone-2026.12/genesis-verified-reuse.zip) |
| [Check both halves of a ticket refund](modules/genesis-batch-drafts/README.md) | **Batch Drafts** | [ZIP](../../../releases/download/standalone-2026.12/genesis-batch-drafts.zip) |
| [Decide whether every summary should include a source quote](modules/genesis-charter-lab/README.md) | **Charter Lab** | [ZIP](../../../releases/download/standalone-2026.12/genesis-charter-lab.zip) |

## Which files do I update?

For contributions, edit the component in `modules/`. File issues in the suite and include the component name, expected result, observed result and smallest reproducible example. The standalone archives contain their own license, source, examples and tests. They run outside the suite. Older repositories preserve their history. Existing clones do not switch automatically.
