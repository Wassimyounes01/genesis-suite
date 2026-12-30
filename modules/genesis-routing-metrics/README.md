![Routing Metrics](docs/cover.svg)

# Routing Metrics

Find out what a finished AI task costs **including failed attempts, retries and rework**. Compare two ways of handling the same job without treating missing costs as free.

**Node.js 20+ · Built-in modules only · MIT · No daemon or model account required**

[Why use it](#why-use-it) · [Quickstart](#quickstart) · [API and examples](#api-and-examples) · [Limits](#limits)

## Why use it

### Which route costs less once you count retries?

In a sample test, a failed attempt costs `$2`, a retry `$3`, rework `$1` and overhead `$0.50`. The full run costs **`$6.50`**, compared with `$3.25` for the other route. Looking only at the successful `$3` retry would reverse the decision.

- **Choose a worker** — Compare routes on the same task with the same requirements. This keeps a run with an easier assignment from winning on price alone.
- **Check usage records** — Look for unknown totals before preparing a budget. A recorded subtotal can explain part of the bill while you track down missing attempts.

> [!TIP]
> Read the [first cost comparison](test/index.test.cjs), then run `node examples/demo.cjs` to see why an incomplete history leaves `attemptCount` unknown.

The prices above are invented test inputs. Your application supplies attempt histories and decides where to send the next job.

## Compare the wait for a finished image description

A chat dashboard may show the duration of the final answer. For an accessibility editor waiting on a caption, time spent on a failed first attempt matters too.

**Worked example** — Record a complete, sequential run where the first route fails after 900 ms and its retry succeeds in 400 ms. The second route succeeds in 800 ms on the same task. In the paired report, compare total `latencyMs` for the runs. Expect 1,300 ms versus 800 ms. Set the first duration to `null` and the affected total should become unknown.

**What you gain** — The team can distinguish a quick retry from a shorter overall wait. Compare caption accuracy separately before changing defaults.

**When to keep it simple** — A stopwatch can suffice for a single attempt. Summing durations does not measure wall time when calls overlap.

## Quickstart

```sh
# Open a terminal inside the extracted project folder.
npm test
npm run demo
```

No dependency installation is needed. Tests use temporary synthetic data and do not contact customers, charge payments or call model providers.

## API and examples

Exports: **analyzeRoutingMetrics**. See [the implementation](index.cjs), [runnable demo](examples/demo.cjs) and [complete input fixtures](test/index.test.cjs).

```js
const {analyzeRoutingMetrics}=require('..');
const observations=[{attemptId:'one',runId:'run-a',taskId:'task-a',taskType:'review',contractId:'checks-v1',contractVersion:'1',route:'worker-a',sequence:1,phase:'initial',status:'passed',historyComplete:false,latencyMs:120}];
console.log(JSON.stringify(analyzeRoutingMetrics(observations),null,2));
```

The tests document valid contracts, stale evidence, missing fields and failure behavior. Synthetic fixtures demonstrate mechanics; their values are not measured product-performance results. Use only authorized inputs in a real workflow.

## How it connects

1. **Record attempts.**
2. **Match contracts.**
3. **Compare outcomes.**

Use this module independently or find it in the **Genesis Suite**. The suite connects planning, bounded workers, adaptation and evidence. Operational orchestration remains the responsibility of the host application.

## Limits

Caller-supplied observations need trustworthy collection. No automatic routing change, quality multiplier or universal savings claim is made.

Workflow memory and recorded lessons do not train model weights. No claim of doubled quality or 59–90% cost savings has been established by these fixtures. Paired accepted-task measurements are required before making a savings claim.

## Verification and contribution

Run `npm test` before proposing changes. Include a reproducer for a defect and preserve negative tests. GitHub Actions runs the same suite on Linux and Windows. The [MIT license](LICENSE) permits reuse and white-label adaptation; keep its copyright notice.
