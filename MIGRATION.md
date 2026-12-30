# Where the projects moved

**If an existing installation works, leave it in place until you need an update.** This guide covers 25 older repositories. Their code and history remain available. There are now 46 maintained projects to choose from. Use the new home for updates and issues.

| Previous choice | Maintained home | What is preserved |
| --- | --- | --- |
| 21 individual Genesis components | [Genesis Suite](COMPONENTS.md) | Each component retains its own package, API, tests, example and standalone ZIP. |
| Agent Workbench | **Agent Pipeline** under `components/workbench` | Keep using the standalone runtime, roles and recovery lab. Adding the rest of the pipeline is optional. |
| Frontier Prompting Autopilot Kit | **Genesis Agent OS** under `frontier.md` | The original `frontier-autopilot` command and standalone library import are available. The OS has a different default import. Choose the standalone ZIP for a drop-in package. |
| Cursor Uncensored planning note | **Worker Conductor** | The editor and reviewer example now covers leap day, a month boundary and an unavailable reviewer. There was no executable to migrate. |
| Dual Uncensored planning note | **LLM Split** | The 70/30 exercise now compares request shares with actual token counts. There was no router installed by the original note. |

## Upgrade one project

1. Find the current project in the [tool directory](TOOLS.md). For a single Genesis module, use the [download table](COMPONENTS.md).
2. Keep your original folder and local changes. Extract the new download into a separate folder. Compare its SHA-256 with the checksum file on the same release.
3. Run `npm test` and `npm run demo` from the new package folder. Repeat a familiar task and a failure case. Compare the output and imports before switching your application.
4. Update any pinned paths deliberately. Your existing Git remote and release URLs do not change automatically. If a local customization breaks, switch back to the previous folder while you resolve it.
5. Send future fixes to the maintained source. An individual ZIP is a distribution of that code. It is safe to skip the ZIP if you already have the matching source directory.

## What counted as duplicate code?

All 84 JavaScript source, demo and test files in the 21 individual Genesis packages matched their bundled versions before consolidation. Workbench contributed another 15 matching JavaScript files. Frontier shared twelve libraries and four agent templates with Genesis Agent OS, but its CLI and standalone import required a separate compatibility check. Documentation and packaging differ. The counts refer to matched files, not independent features.

## What stayed separate?

- **Instant Compression** can restore a packed log independently. **Agent Workshop** also plans and reviews tasks. A user who just wants to fold a log can keep the smaller tool.
- **Genesis Prompt Expert** writes prompts from a goal. **Genesis Prompt Kit** renders a repeatable contract for an assigned task. Use the former in everyday chat and the latter when a workflow needs structured inputs.
- **Batch Fit** plans a fixed group of requests. **Inference Admission** decides whether a new job can start right now.
- **Reel Signal Lab**, **Scene Preflight** and **AI Video Studio Kit** cover planning, scene checks and existing footage respectively. You can start at any stage.
- **Agent OS** routes calls among adapters. **Genesis Agent OS** prepares project-specific work. Similar titles describe different operations.

[Compare workflows](WORKFLOWS.md) · [Browse the maintained projects](TOOLS.md)
