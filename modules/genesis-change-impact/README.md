![Change Impact](docs/cover.svg)

# Change Impact

After you edit a shared file, see **which tests, documentation and downloads need a second look**. The tool follows the connections you record between files.

**Node.js 20+ · Built-in modules only · MIT · No daemon or model account required**

[Why use it](#why-use-it) · [Quickstart](#quickstart) · [API and examples](#api-and-examples) · [Limits](#limits)

## Why use it

### Which other files need another look?

In the demo, both `docs/api.md` and `test/core.test.cjs` depend on `lib/core.cjs`. Mark that library as changed and both show up in `impacted`. The `via` field shows why each one appeared.

- **Review an API change** — Find the pages that describe a changed function alongside the tests that check it. Update examples while you still have the change in mind.
- **Refresh a download** — Record which package depends on a generated file. A change to the original source can then flag the package even when nobody edited it directly.

> [!TIP]
> Run `node examples/demo.cjs` and follow each `via` back to the changed file in the [three-file example](examples/demo.cjs).

The map is only as complete as the connections you supply. Investigate an unmapped change before deciding which checks to skip.

## Find the download affected by a date format change

A chat assistant looking at the revised date formatter can suggest a unit test. It may never see the sample file that customers import into another system.

**Worked example** — Record a chain in which `export.cjs` depends on `dates.cjs` and `sample.csv` depends on `export.cjs`. Add an unrelated icon as a separate entry. Mark only `dates.cjs` as changed. The report should include the exporter and the sample, with `via` pointing from the sample back to the exporter. The icon should stay out.

**What you gain** — The team can follow the chain to the exact download worth reopening. Try an unlisted change and check for an `unmatched-change` gap.

**When to keep it simple** — A short checklist suffices for a single isolated file. The tool can only follow relationships you record.

## Quickstart

```sh
# Open a terminal inside the extracted project folder.
npm test
npm run demo
```

No dependency installation is needed. Tests use temporary synthetic data and do not contact customers, charge payments or call model providers.

## API and examples

Exports: **analyzeChangeImpact**. See [the implementation](index.cjs), [runnable demo](examples/demo.cjs) and [complete input fixtures](test/index.test.cjs).

```js
const {analyzeChangeImpact}=require('..');
const manifest={schemaVersion:1,entries:[{path:'lib/core.cjs',kind:'file',dependsOn:[]},{path:'test/core.test.cjs',kind:'test',dependsOn:['lib/core.cjs']},{path:'docs/api.md',kind:'doc',dependsOn:['lib/core.cjs']}]};
console.log(JSON.stringify(analyzeChangeImpact(manifest,['lib/core.cjs']),null,2));
```

The tests document valid contracts, stale evidence, missing fields and failure behavior. Synthetic fixtures demonstrate mechanics; their values are not measured product-performance results. Use only authorized inputs in a real workflow.

## How it connects

1. **Declare dependencies.**
2. **Trace consumers.**
3. **Expose gaps.**

Use this module independently or find it in the **Genesis Suite**. The suite connects planning, bounded workers, adaptation and evidence. Operational orchestration remains the responsibility of the host application.

## Limits

Only declared dependencies are covered. Unmapped changes and stale evidence are gaps, not inferred green checks.

Workflow memory and recorded lessons do not train model weights. No claim of doubled quality or 59–90% cost savings has been established by these fixtures. Paired accepted-task measurements are required before making a savings claim.

## Verification and contribution

Run `npm test` before proposing changes. Include a reproducer for a defect and preserve negative tests. GitHub Actions runs the same suite on Linux and Windows. The [MIT license](LICENSE) permits reuse and white-label adaptation; keep its copyright notice.
