![Product flow](docs/cover.svg)

# Constraint Compiler

Turn a list of actions a task will take into a **review checklist**. Each rule explains what must hold, how it can go wrong and what to test.

**CommonJS · Built-in modules only · Node.js 22.23.2 / 24.14.0 · MIT**

## Which check would catch an outdated approval?

Imagine a report passed review on Monday and someone edited it on Tuesday. For a source review the compiler suggests `reject-stale-byte-proof`. The suggested test changes the file and checks that Monday’s result can no longer approve it.

- **Prepare a release** — Declare that the task packages files. Ask the reviewer to check the approved files and look for private material before sharing.
- **Review an AI request** — Declare a call to a model. Include the entire request in its size check and flag any missing usage figures before comparing costs.

> [!TIP]
> Run `node examples/demo.cjs`. Find `reject-stale-byte-proof` in the output and follow its rule, counterexample and test.

The compiler suggests checks. Your team still needs to run them and resolve any gaps in the declared actions.

## Catch the green build that ran zero tests

A chat assistant reading a successful command exit can describe the build as passing even if a misspelled filter skipped every relevant check.

**Worked example** — Declare the `execution-receipt` effect when preparing the review checklist for a test runner. Look for `reject-vacuous-success`. Use the suggested check to try a run with zero assertions and another with only skipped tests. Your runner should decline both as evidence. Then run the two required tests and compare the count with the expected two.

**What you gain** — The reviewer gets a reproducible way to distinguish a command that finished from a test suite that covered the change.

**When to keep it simple** — If your runner already enforces these cases, keep that check. The compiler proposes tests and leaves execution to your team.

## Use it when

Teaching a worker a narrow invariant and its counterexample before a review.

The library runs locally with the Node.js versions listed above. No model account or background service is required.

## Start locally

```sh
npm test
npm run demo
npm run verify
```

```js
const { compileConstraints } = require('./');
```

See the [working demo](examples/demo.cjs) and [complete test fixtures](test/index.test.cjs) for exact request shapes. The demo uses public synthetic input; its numbers are examples, not product-performance measurements.

## Flow

```mermaid
flowchart LR
  A["Declare effects"] --> B["Select candidate rules"] --> C["Execute real checks"]
```

| Contract | Visible result | Host responsibility |
| --- | --- | --- |
| Explicit inputs and limits | Bounded output and named gaps | Choose authorized source and task scope |
| Exact bytes or observed values | Provenance or explicit unknowns | Collect trustworthy evidence |
| Candidate result | A reviewable draft or diagnostic | Perform current checks and final review |

## Limits

The catalog is advisory. Compiling a rule executes no checks, grants no authority and promotes no lesson. Unknown effects, contradictions and budget omissions remain visible gaps.

No quality multiplier or general token/cost reduction is established here. Keep failed attempts and missing usage in any comparison. These modules neither train model weights nor replace governing controls.

## Inventory and verification

[FILES.json](FILES.json) lists exact exported files and SHA-256 hashes; it excludes itself from its own hash set. [SOURCE-MANIFEST.json](SOURCE-MANIFEST.json) records the original code inputs by portable name and hash. [LOCAL-VERIFICATION.json](LOCAL-VERIFICATION.json) records actual local test counts, runtime and demo status. CI covers the declared Node versions on Linux and Windows; configured jobs are not claimed as already executed.

Original code and its bundled local dependencies use the [MIT license](LICENSE). Preserve that notice when adapting the package. No third-party npm code is bundled.
