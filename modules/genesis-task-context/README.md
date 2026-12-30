![Product flow](docs/cover.svg)

# Task Context

Give an AI reviewer **only the source lines it needs**, with the original file name and line numbers intact. You can check a quote against the file and see what was left out.

**CommonJS · Built-in modules only · Node.js 22.23.2 / 24.14.0 · MIT**

## Can a reviewer trace the quote back to the file?

The [sample file](examples/source.cjs) contains two functions. Select line 2 and the prompt includes `2 | function second() { return 2; }`. The first function stays out, and the line number still matches the original.

- **Investigate one function** — Choose a known line range or a phrase near the code you care about. Keep a narrow question from dragging a whole file into the chat.
- **Spot incomplete evidence** — Check the reported gaps when a requested phrase is missing or an excerpt exceeds the budget. Fix the selection before asking for a verdict.

> [!TIP]
> Run `node examples/demo.cjs` and compare `numberedText` with line 2 of the sample. Check the `gaps` list before using the result.

You choose the files and ranges. Review the excerpt for private information and include any surrounding code that changes its meaning.

## Find the right timeout in a file with two similar settings

Searching a file by hand and pasting the first match into chat can lead an assistant to change the upload timeout when the problem affects downloads.

**Worked example** — Use a sample file where `timeoutMs` appears once in the upload section and again in the download section. Select the phrase without specifying which occurrence to use. Check for the `anchor-ambiguous` gap. Request occurrence 2 with one surrounding line on each side, leaving enough room in the file and the prompt budget. Confirm that the excerpt names the download section.

**What you gain** — The reviewer can check the original line numbers and catch an ambiguous selection before recommending a change.

**When to keep it simple** — A short file may be clearer in full. A narrow excerpt can miss shared defaults or overrides elsewhere.

## Use it when

Bounded source reviews, isolated workers and precise code investigation.

The library runs locally with the Node.js versions listed above. No model account or background service is required.

## Start locally

```sh
npm test
npm run demo
npm run verify
```

```js
const { compileTaskContext } = require('./');
```

See the [working demo](examples/demo.cjs) and [complete test fixtures](test/index.test.cjs) for exact request shapes. The demo uses public synthetic input; its numbers are examples, not product-performance measurements.

## Flow

```mermaid
flowchart LR
  A["Select ranges"] --> B["Show numbered code"] --> C["Expose context gaps"]
```

| Contract | Visible result | Host responsibility |
| --- | --- | --- |
| Explicit inputs and limits | Bounded output and named gaps | Choose authorized source and task scope |
| Exact bytes or observed values | Provenance or explicit unknowns | Collect trustworthy evidence |
| Candidate result | A reviewable draft or diagnostic | Perform current checks and final review |

## Limits

Filtering is heuristic and source reads require a stable caller-owned tree. Only supplied ranges are covered. The complete context prompt is budgeted; callers still account for the rest of their worker request.

No quality multiplier or general token/cost reduction is established here. Keep failed attempts and missing usage in any comparison. These modules neither train model weights nor replace governing controls.

## Inventory and verification

[FILES.json](FILES.json) lists exact exported files and SHA-256 hashes; it excludes itself from its own hash set. [SOURCE-MANIFEST.json](SOURCE-MANIFEST.json) records the original code inputs by portable name and hash. [LOCAL-VERIFICATION.json](LOCAL-VERIFICATION.json) records actual local test counts, runtime and demo status. CI covers the declared Node versions on Linux and Windows; configured jobs are not claimed as already executed.

Original code and its bundled local dependencies use the [MIT license](LICENSE). Preserve that notice when adapting the package. No third-party npm code is bundled.
