![Regression Memory](docs/cover.svg)

# Regression Memory

Keep a reproducible record of **what broke and how the team proved the fix**. If a later edit makes that proof stale, reviewers can reopen the issue.

**Node.js 22.23.2 / 24.14.0 · Built-in modules only · MIT · No daemon or model account required**

[Why use it](#why-use-it) · [Quickstart](#quickstart) · [API and examples](#api-and-examples) · [Limits](#limits)

## Why use it

### Can you prove an old bug stayed fixed?

A sample module returns `0` when its test expects `1`. The example preserves the failed run, changes the module to return `1` and runs the same checks again. If someone removes the saved proof, the issue can reopen.

- **Hand off a tricky bug** — Give the next developer the original failing test, command and result so they can reproduce the exact problem.
- **Review a proposed fix** — Compare the passing run with the original test. Catch an apparent success caused by dropping a check or changing what it expects.

> [!TIP]
> Run `node examples/demo.cjs`. Read the named test results for a confirmed fix and a reopened resolution in the [worked cases](test/index.test.cjs).

Keep the original files and test results available. A missing record calls for another check and does not by itself mean the bug returned.

## Prove a weekend booking bug stayed fixed

An assistant may report that the booking tests pass after a repair. That result is difficult to trust if the failing weekend test quietly disappeared during the edit.

**Worked example** — Capture a failing test where the app rejects a valid Saturday reservation alongside a passing weekday test. Record the failing run, repair the scheduling code and rerun the same test file. Supply the new passing run to `resolveRegression`. For a second trial, delete the Saturday assertion from a copy of the test and submit that run instead. The changed test cannot close the original issue.

**What you gain** — The reviewer can compare the original failure and new result against the same test. A weaker test needs a new contract.

**When to keep it simple** — Use your regular test runner for a quick local fix. Preserving this history requires compatible test records from both runs.

## Quickstart

```sh
# Open a terminal inside the extracted project folder.
npm test
npm run demo
```

No dependency installation is needed. Tests use temporary synthetic data and do not contact customers, charge payments or call model providers.

## API and examples

Exports: **createRegression, resolveRegression, reopenRegression**. See [the implementation](index.cjs), [runnable demo](examples/demo.cjs) and [complete input fixtures](test/index.test.cjs).

```js
// Executable synthetic lifecycle fixture; never a claim of real reviewer approval.
const {spawnSync}=require('node:child_process');
console.log('Synthetic Regression Memory lifecycle with real temporary files and checks.');
const env={...process.env};delete env.NODE_TEST_CONTEXT;
const r=spawnSync(process.execPath,['--test','--test-reporter=tap','test/index.test.cjs'],{cwd:require('node:path').resolve(__dirname,'..'),stdio:'inherit',env,windowsHide:true,timeout:60000});
process.exitCode=r.status===0?0:1;
```

The tests document valid contracts, stale evidence, missing fields and failure behavior. Synthetic fixtures demonstrate mechanics; their values are not measured product-performance results. Use only authorized inputs in a real workflow.

## How it connects

1. **Capture failure.**
2. **Retain the test.**
3. **Verify or reopen.**

Use this module independently or find it in the **Genesis Suite**. The suite connects planning, bounded workers, adaptation and evidence. Operational orchestration remains the responsibility of the host application.

## Limits

Requires typed Node TAP check results from the supported Node.js 22.23.2 or 24.14.0 lines. Node.js 20 output is intentionally rejected because it lacks the check-type metadata needed to distinguish suites from executed tests. A useful reproducer must be authored and executed; this module does not generate tests or authenticate the runner.

Workflow memory and recorded lessons do not train model weights. No claim of doubled quality or 59–90% cost savings has been established by these fixtures. Paired accepted-task measurements are required before making a savings claim.

## Verification and contribution

Run `npm test` before proposing changes. Include a reproducer for a defect and preserve negative tests. GitHub Actions runs the same suite on Linux and Windows. The [MIT license](LICENSE) permits reuse and white-label adaptation; keep its copyright notice.
