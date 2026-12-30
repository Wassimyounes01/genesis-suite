![Product flow](docs/cover.svg)

# Batch Drafts

Combine **two to four independent code reviews** into one prompt. A team reviewing several functions in the same file can share the source while keeping each answer tied to the right question.

**CommonJS · Built-in modules only · Node.js 22.23.2 / 24.14.0 · MIT**

## Can two reviewers share a file without mixing up their answers?

One reviewer needs to describe `first()` and another needs `second()`. The [sample file](examples/source.cjs) contains both. The demo reads it once, prepares two questions and validates separate answers quoting `return 1` and `return 2`.

- **Review a small change** — Ask one question per changed function and require a matching line quote, so a correct answer about one function cannot stand in for the other.
- **Check the reply** — Match each returned answer to its task ID. Spot a missing result before passing a batch to a human reviewer.

> [!TIP]
> Run `node examples/demo.cjs`. Look for `tasks` equal to `2`, `sourceReads` equal to `1` and `accepted` set to `false`.

All tasks must use the same worker settings and be answerable independently. The demo simulates replies and leaves approval to a fresh review.

## Check both halves of a ticket refund

Ask a chat assistant to review two refund functions in one message and it might explain the eligibility rule twice while overlooking the amount returned.

**Worked example** — Give `compileBatch` two review questions about a fictional ticket shop. Limit `eligible` to lines 8–12 and `amount` to lines 20–24 of the same file. Ask whether a cancelled ticket qualifies and whether the fee is returned. Try validating two `safe` verdicts that both quote line 10. The amount answer fails because its evidence falls outside its assigned lines.

**What you gain** — Each answer needs its own evidence. Correct the second quote and check that both IDs appear exactly once before reviewing the reasoning.

**When to keep it simple** — For one question, paste the function directly. A valid quote still needs a human to judge what it proves.

## Use it when

Two to four static source-review drafts on the same declared worker configuration.

The library runs locally with the Node.js versions listed above. No model account or background service is required.

## Start locally

```sh
npm test
npm run demo
npm run verify
```

```js
const { compileBatch, validateBatchResult } = require('./');
```

See the [working demo](examples/demo.cjs) and [complete test fixtures](test/index.test.cjs) for exact request shapes. The demo uses public synthetic input; its numbers are examples, not product-performance measurements.

## Flow

```mermaid
flowchart LR
  A["Group independent tasks"] --> B["Share filtered context"] --> C["Validate each draft"]
```

| Contract | Visible result | Host responsibility |
| --- | --- | --- |
| Explicit inputs and limits | Bounded output and named gaps | Choose authorized source and task scope |
| Exact bytes or observed values | Provenance or explicit unknowns | Collect trustworthy evidence |
| Candidate result | A reviewable draft or diagnostic | Perform current checks and final review |

## Limits

Tasks require explicit selectors and cannot depend on one another. Full prompt budgets include contracts, constraints and formatting. Validation checks the compiled snapshot; use separately trusted request pins and fresh current-byte review. No provider call or savings is implied.

No quality multiplier or general token/cost reduction is established here. Keep failed attempts and missing usage in any comparison. These modules neither train model weights nor replace governing controls.

## Inventory and verification

[FILES.json](FILES.json) lists exact exported files and SHA-256 hashes; it excludes itself from its own hash set. [SOURCE-MANIFEST.json](SOURCE-MANIFEST.json) records the original code inputs by portable name and hash. [LOCAL-VERIFICATION.json](LOCAL-VERIFICATION.json) records actual local test counts, runtime and demo status. CI covers the declared Node versions on Linux and Windows; configured jobs are not claimed as already executed.

Original code and its bundled local dependencies use the [MIT license](LICENSE). Preserve that notice when adapting the package. No third-party npm code is bundled.
