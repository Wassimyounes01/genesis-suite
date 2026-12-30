![Product flow](docs/cover.svg)

# Paired Experiments

Compare an original prompt with a rewrite on **the same tasks and scoring rules**. See whether a shorter version still does the job and which measurements are missing.

**CommonJS · Built-in modules only · Node.js 22.23.2 / 24.14.0 · MIT**

## Did the shorter prompt still pass the same tests?

The sample test supplies two cases and invented usage records. The original counts 2,000 worker tokens and the rewrite counts 800, a 60% drop in this example. Remove one result and the comparison marks the missing total as unknown.

- **Check a shorter prompt** — Pick the required outcomes before anyone sees the answers. Compare blind grades alongside token counts so a cheaper but less useful draft is visible.
- **Check for overfitting** — Reserve at least one task that nobody used to tune the rewrite. Include it in the comparison before deciding to switch.

> [!TIP]
> Read the [first paired test](test/index.test.cjs), then run `node examples/demo.cjs` to see why an experiment with no observations reports `null` for savings.

Supply the runs, retries and independent grades yourself. The example numbers illustrate the calculation and cannot predict your model bill.

## See what a cheaper receipt parser quietly loses

Comparing two polished chat answers side by side can hide a tradeoff. The new prompt might improve ordinary receipts while dropping the currency on a refund.

**Worked example** — Register two receipt cases worth five points each, keeping the refund aside until evaluation. Run both versions on each case with the same model and collect independent blind scores. Suppose the original earns 4 and 5 while the rewrite earns 5 and 4. Both total 9. Inspect the per-case comparison for the refund regression, even if the rewrite used fewer tokens.

**What you gain** — A tie in points can hide which customer document got worse. Check that the refund regression prevents the quality target from passing.

**When to keep it simple** — For a casual rewrite, compare by eye. The library needs real run records and grades to support a decision.

## Use it when

Preregistered baseline/candidate diagnostics with held-out cases and explicit rubrics.

The library runs locally with the Node.js versions listed above. No model account or background service is required.

## Start locally

```sh
npm test
npm run demo
npm run verify
```

```js
const { preregisterExperiment, analyzeExperiment, normalizeCodexUsage } = require('./');
```

See the [working demo](examples/demo.cjs) and [complete test fixtures](test/index.test.cjs) for exact request shapes. The demo uses public synthetic input; its numbers are examples, not product-performance measurements.

## Flow

```mermaid
flowchart LR
  A["Freeze the contract"] --> B["Retain every attempt"] --> C["Compare matched pairs"]
```

| Contract | Visible result | Host responsibility |
| --- | --- | --- |
| Explicit inputs and limits | Bounded output and named gaps | Choose authorized source and task scope |
| Exact bytes or observed values | Provenance or explicit unknowns | Collect trustworthy evidence |
| Candidate result | A reviewable draft or diagnostic | Perform current checks and final review |

## Limits

Caller-supplied grades and histories need trustworthy collection. Checksums do not authenticate a grader. Missing telemetry stays unknown; worker tokens do not establish whole-pipeline cost. Diagnostic cases do not prove general performance.

No quality multiplier or general token/cost reduction is established here. Keep failed attempts and missing usage in any comparison. These modules neither train model weights nor replace governing controls.

## Inventory and verification

[FILES.json](FILES.json) lists exact exported files and SHA-256 hashes; it excludes itself from its own hash set. [SOURCE-MANIFEST.json](SOURCE-MANIFEST.json) records the original code inputs by portable name and hash. [LOCAL-VERIFICATION.json](LOCAL-VERIFICATION.json) records actual local test counts, runtime and demo status. CI covers the declared Node versions on Linux and Windows; configured jobs are not claimed as already executed.

Original code and its bundled local dependencies use the [MIT license](LICENSE). Preserve that notice when adapting the package. No third-party npm code is bundled.
