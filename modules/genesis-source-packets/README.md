![Source Packets](docs/cover.svg)

# Source Packets

Send an AI assistant **the actual code it needs** when it cannot open your project folder. Source Packets bundles selected text, file names and fingerprints into a prompt you can inspect.

**Node.js 20+ · Built-in modules only · MIT · No daemon or model account required**

[Why use it](#why-use-it) · [Quickstart](#quickstart) · [API and examples](#api-and-examples) · [Limits](#limits)

## Why use it

### How can an assistant review code it cannot open?

Give the demo just `examples/demo.cjs`. Its output lists one file read, shows the code in `excerpts` and includes that text in `prompt`. An assistant receiving the prompt can discuss the function call without access to your computer.

- **Ask for a second opinion** — Select a function and its test together. A reviewer can compare expected and actual behavior without needing the entire project.
- **Check the handoff** — Look for missing, blocked or shortened excerpts before sending the prompt. If the relevant lines are absent, narrow the request or adjust the budget.

> [!TIP]
> Run `node examples/demo.cjs`. Compare the `excerpts` entry with the [original source](examples/demo.cjs), then inspect the assembled `prompt`.

Inspect the text for private information before sharing it. Filtering can miss sensitive content, and the tool does not isolate the receiving assistant.

## Hand over the rule and its tests together

Copying a coupon function into chat gives a reviewer the code but can omit the tests that explain whether a discount applies on its expiry date.

**Worked example** — Choose two small files, `coupon.cjs` and `coupon.test.cjs`, and build a packet with enough space for both. Confirm that the text of each appears with its file name. Now try a mistyped test path. Look for a `missing` entry in the manifest. Correct the path before asking the assistant to compare the rule against the test.

**What you gain** — The person sending the request can spot incomplete input before a reviewer spends time explaining the wrong behavior. Inspect the actual excerpts before sharing.

**When to keep it simple** — Paste a single short public snippet directly when that is all the reviewer needs. You control which files are appropriate to share.

## Quickstart

```sh
# Open a terminal inside the extracted project folder.
npm test
npm run demo
```

No dependency installation is needed. Tests use temporary synthetic data and do not contact customers, charge payments or call model providers.

## API and examples

Exports: **buildSourcePacket**. See [the implementation](index.cjs), [runnable demo](examples/demo.cjs) and [complete input fixtures](test/index.test.cjs).

```js
const {buildSourcePacket}=require('..');
console.log(JSON.stringify(buildSourcePacket({root:require('node:path').resolve(__dirname,'..'),paths:['examples/demo.cjs']}),null,2));
```

The tests document valid contracts, stale evidence, missing fields and failure behavior. Synthetic fixtures demonstrate mechanics; their values are not measured product-performance results. Use only authorized inputs in a real workflow.

## How it connects

1. **Select files.**
2. **Filter and bound.**
3. **Attach evidence.**

Use this module independently or find it in the **Genesis Suite**. The suite connects planning, bounded workers, adaptation and evidence. Operational orchestration remains the responsibility of the host application.

## Limits

Heuristic filtering can miss encoded secrets or block safe credential-related code. Review selected source. This is not an operating-system sandbox.

Workflow memory and recorded lessons do not train model weights. No claim of doubled quality or 59–90% cost savings has been established by these fixtures. Paired accepted-task measurements are required before making a savings claim.

## Verification and contribution

Run `npm test` before proposing changes. Include a reproducer for a defect and preserve negative tests. GitHub Actions runs the same suite on Linux and Windows. The [MIT license](LICENSE) permits reuse and white-label adaptation; keep its copyright notice.
