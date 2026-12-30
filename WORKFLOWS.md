# Four ways to compare the tools with your current AI setup

**Use your own assistant as the baseline.** Pick one repeated problem and a small example where you know the correct answer. Use the same source, model, permissions and output requirements in both runs. Compare the result before you compare speed.

The cases below are practice exercises. You choose the tools and carry the result from one step to the next. No automatic connection between projects is assumed.

## 1. Cut down a long log without losing the failure

**The problem** — A factory technician asks, “Which scan failed, and can we reproduce the original sequence?” A chat summary can report one rejection but lose the exact position. Plain text search is already a strong choice if all you need is the line number.

**Try it.** Make a synthetic file with 120 lines of `SCAN OK`, one line of `SCAN REJECTED` and another 79 lines of `SCAN OK`. End each line with a single newline. Keep the file as a control.

1. Ask the current assistant for the failing line, the total scan count and the number of successes before and after the rejection.
2. Use **Instant Compression** to fold repeated lines. Inspect the reduced view and ask the same question. Restore the original file from the archive.
3. Compare all four answers and the restored bytes. Expect line **121** out of **200**, with **120** successful scans before and **79** after. A missing newline is a failed restoration.
4. Try a second log where each line has a unique timestamp. Compare sizes again. Keep the original if the archive grows or the view becomes harder to interpret.

**What changes** — A reversible archive gives you a way to recover the source after shortening the display. Disk size, text sent to an assistant and billed tokens are three separate measurements. Record the one you actually care about.

## 2. Decide whether a faster answer saves time

**The problem** — A product team sees a very fast final answer in a dashboard. The person waiting for it remembers an error first.

| Illustrative run | First attempt | Retry | Sequential wait | Final answer |
| --- | ---: | ---: | ---: | --- |
| A | 900 ms failure | 400 ms | 1,300 ms | Correct |
| B | 800 ms success | None | 800 ms | Correct |

Looking only at the final call favors A. Counting the entire sequence favors B by **500 ms**. This is arithmetic on a fictional example, not a measured speedup.

1. Start with [Routing Metrics](modules/genesis-routing-metrics/README.md) and log each attempt, including errors. Unknown durations stay unknown. For overlapping work, use a separate wall clock.
2. Use [Paired Experiments](modules/genesis-paired-experiments/README.md) to compare answers against the same requirements. A receipt parser that drops the refund currency fails even if its average score improves.
3. Track prompt tokens, answer tokens, retries, tool calls and correctness for each case. Only estimate currency cost when you know the applicable prices.
4. If you have a single request and no retries, a stopwatch plus the final answer may settle the question.

**Decision** — Keep the change only if the required answers still pass and the measurement that matters improves. Recheck on unseen cases before adopting it more widely.

## 3. Fit a product demo into one minute

**The problem** — A writer asks for a one-minute script. The presenter needs four seconds without speech to show the result. A word count alone can consume the entire shot.

1. Read the first draft aloud and time the pause. With **Reel Signal Lab**, model 150 words at 150–165 words per minute plus four seconds. The estimate spans **58.5–64 seconds**. At 135 words the estimate is **53.1–58 seconds**.
2. For a planned animation, use **Scene Preflight** to check the planned format, coverage and scene settings. A vertical plan can still have a square output setting. Inspect a test frame on a phone.
3. For existing footage, use **AI Video Studio Kit** to try a captioned cut instead. Check that the crop preserves the product and that the last caption ends on a complete idea.

**Decision** — Keep the pause. Cut a sentence if the timed read overruns. If the source is already a finished 55-second clip, a stopwatch and a phone review may be all you need. These checks cannot predict viewer retention.

## 4. Catch a green release that skipped an essential check

**The problem** — A navigation change has four passing layout tests. The brief also requires keyboard access. A chat summary of the test log can truthfully say that every listed test passed.

1. Before editing, write two requirements, `layout` and `keyboard`. Define what counts as a pass. For example, the menu must open with the keyboard, move focus predictably and close with Escape.
2. Give the reviewer a packet containing only the four layout results. **Verified Handoff** should flag the missing check when the requirements and evidence are configured accordingly.
3. Run the keyboard tests, record the reviewed revision and try again. Use [Evidence Collector](modules/genesis-evidence-collector/README.md) to compare the actual file with its check and review evidence.
4. Change one byte after review. An earlier pass cannot establish that the new file passed. Repeat the affected checks and review.

**What changes** — The recipient has a specific gap to resolve instead of an ambiguous status message. This depends on trustworthy checks. For a small change with one owner and one reliable test command, running that command directly may be enough.

## A comparison sheet you can reuse

| Measure | Current setup | With the tool | Keep or revert? |
| --- | --- | --- | --- |
| Required outputs correct / total | | | |
| Failed boundary cases | | | |
| Full time including retries | | | |
| Input and output tokens separately | | | |
| Tool calls, errors and retries | | | |
| Setup time and manual corrections | | | |

Mark missing data as **unknown**. Avoid treating repeated runs of the same case as separate kinds of evidence.

[Choose a project](TOOLS.md) · [Get one component](COMPONENTS.md) · [Return to the suite](README.md)
