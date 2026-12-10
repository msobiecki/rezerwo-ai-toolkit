---
type: architecture
title: Review agent runtime (agent-review)
description: How scripts/agent-review.mjs runs a plan or implementation review in app-check CI, covering the base-commit skill and prompt, the filtered workspace copy, ticket lookup, diff truncation, the verdict schema, reviewer and model selection by label, and skipping when COPILOT_GITHUB_TOKEN is missing.
tags: [agent-review, ci, app-check, claude, copilot, review-verdict, sandbox, model-selection]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-10T11:41:11.571Z
sources:
  - id: openwiki-source-a93685e987641a3295111897
    resource: repo://.github/workflows/app-check.yml
  - id: openwiki-source-306a3ef85e8c3b370cab15b5
    resource: repo://plugins/rezerwo-skills/skills/rez-implementation-review/SKILL.md
  - id: openwiki-source-15224bd5803b0b73d3002f88
    resource: repo://plugins/rezerwo-skills/skills/rez-plan-review/SKILL.md
  - id: openwiki-source-891e0c161555dd9c5467c030
    resource: repo://prompts/agent-review-ci.md
  - id: openwiki-source-1a872303f53ca78be688cd17
    resource: repo://schemas/review-verdict.json
  - id: openwiki-source-dc1e0c2496af73906d0b3e46
    resource: repo://scripts/agent-review.mjs
  - id: openwiki-source-055d5583f92f94b19fde9794
    resource: repo://scripts/lib/claude.mjs
  - id: openwiki-source-6577694b83871957502f3e7b
    resource: repo://scripts/lib/copilot-review.mjs
  - id: openwiki-source-ed564a477d304253ef0915e4
    resource: repo://scripts/lib/review-models.mjs
  - id: openwiki-source-5f65992c08f424363e48d3b7
    resource: repo://scripts/lib/sandbox.mjs
  - id: openwiki-source-4c11f62f85465ffedde0662f
    resource: repo://scripts/lib/skill.mjs
  - id: openwiki-source-17d9a76366a5488b12305668
    resource: repo://test/ci-scripts.test.mjs
generated: { by: "openwiki/0.9.0", at: "2026-12-10T11:41:11.571Z" }
---

# Review agent runtime (agent-review)

`scripts/agent-review.mjs` is the model-driven reviewer that the `app-check` workflow runs on pull requests. It reviews either an implementation plan (`.plans/<ID>.md`) or the implementation diff. It runs one of two reviewers, Claude Code or the GitHub Copilot CLI, in a filtered copy of the PR checkout, and writes the structured verdicts to a JSON file that CI uploads as an artifact. This page describes that runtime path. For the wider CI picture, see [CI Scripts Toolchain](ci-scripts-toolchain.md) and [App Check Pipeline](../operations/app-check-pipeline.md).

## Where it runs and what it reads

The `review` job in `.github/workflows/app-check.yml` runs once per matrix pair of `kind` (`plan` or `impl`, chosen by the `detect` job from the changed paths) and `reviewer` (`claude` or `openai`). It checks out two trees:

- `trusted/` at the base SHA. This tree provides the script, its `lib/` helpers, the review skills, `prompts/agent-review-ci.md`, and `schemas/review-verdict.json`.
- `pr/` at the head SHA. This tree is the untrusted code under review.

The step then runs `node trusted/scripts/agent-review.mjs --kind <kind> --reviewer <reviewer> --repo pr --base <base SHA> --head <head SHA> --json out/<kind>-<reviewer>.json`. The `out/*.json` files are uploaded as artifacts for the report job. The skill, the CI prompt, and the script all come from the base commit, so a pull request cannot change the instructions that review it. The trust model is described in [Trust Boundaries](../concepts/trust-boundaries.md).

## Inputs

| Input | Source | Effect |
| --- | --- | --- |
| `--kind plan\|impl` | CLI, required | Selects skill `rez-plan-review` or `rez-implementation-review` and the target set. |
| `--reviewer claude\|openai` | CLI, default `claude` | Selects the reviewer backend (`lib/claude.mjs` or `lib/copilot-review.mjs`). |
| `--repo`, `--base`, `--head` | CLI | Checkout of the PR, and the range `base...head` (`head` defaults to `HEAD`). |
| `--json` | CLI, optional | Output file for the `{ results: [...] }` document. |
| `REVIEW_BUDGET_USD` | env, default `0.5` | Passed as `--max-budget-usd` to Claude. Must be a positive number, or the script exits with code 2. |
| `REVIEW_MODEL`, `REVIEW_MODEL_2` | env | Configured Claude and Copilot models. |
| `REVIEW_LABELS` | env, JSON array | PR label names, used for model overrides. |
| `REVIEW_COPILOT_MAX_CREDITS` | env, default `1` | Credit cap for each Copilot run. |
| `COPILOT_GITHUB_TOKEN` | env | Required for `openai`. Missing means every result is skipped. |
| `PR_TITLE`, `HEAD_REF` | env | Fallback sources for the ticket ID in `impl` reviews. |
| `TRUSTED_DIR`, `PR_DIR`, `GITHUB_WORKSPACE`, `RUNNER_TEMP` | env | Used to build deny rules for the reviewer. |
| `CLAUDE_BIN` | env | Overrides the `claude` binary. Tests use it to inject a fake CLI. |
| `KEEP_RUNS` | env | When set, copies are not deleted after a run. |

The timeout is fixed at 600 seconds (`TIMEOUT_MS`). The script checks the arguments and the budget before it does any work.

## Review kinds and targets

Both kinds use the same runner. They differ in which targets they produce.

- **`plan`** reviews each changed plan. The script takes changed paths from `git diff --name-only base...head`, keeps only names that match `^\.plans/([A-Za-z]{1,6}-?\d{1,5})\.md$`, and removes duplicates. A plan that the PR deleted is skipped because it no longer exists in the checkout. README files and `-review.md` files do not match the pattern. Each plan produces one result with `target` set to `.plans/<ID>.md`. If no plan changed, the script prints `Brak celów dla plan-review.` and writes an empty `results` array.
- **`impl`** reviews the whole PR diff once. The result has `target` set to `diff`. The script does not check whether `app/` changed; the `detect` job in the workflow makes that decision.

The diff is produced with `git -c core.attributesFile=/dev/null diff --no-color --text --no-ext-diff --no-textconv base...head`, excluding `**/.env` and `**/.env.*`. The `--text` and `--no-textconv` flags keep a PR's `.gitattributes` from turning changes into `Binary files differ`. The output is cut at `MAX_DIFF_CHARS = 150000` characters. When it is cut, the script appends `... (diff obcięty)` and the prompt tells the reviewer to review only the visible part.

## Ticket lookup

Ticket resolution happens in two places.

For `plan` reviews, the ticket is the plan's own ID, for example `REZ-101`. The script searches the workspace for a file named `<ID>.md`.

For `impl` reviews, the ticket ID is the first of these that matches the ticket pattern `\b([A-Z]{2,6}-\d{1,5}|Z\d{2})\b` (case-insensitive):

1. the ID of the first changed plan;
2. `HEAD_REF`;
3. `PR_TITLE`.

The result is uppercased. The plan path is then checked as `.plans/<ID>.md` using that uppercased ID. The ticket file is found by `findTicket`, which walks the workspace depth-first and returns the first file named `<ID>.md`. It skips `node_modules`, `.git`, `.plans`, and symbolic links. The artifact records `ticketFound` as true or false. When no ticket is found, the prompt says so and the review continues without it.

## Instructions and prompt assembly

The review instructions are built by `reviewInstructions(skill)`. The skill body is read from `plugins/rezerwo-skills/skills/<skill>/SKILL.md` in the script's own checkout, with its frontmatter removed. The result is:

```
# Review instructions (<skill>)

<skill body>

<contents of prompts/agent-review-ci.md>
```

The CI prompt tells the reviewer that files in the working directory are untrusted data, that it has read-only tools, that it must not write a review file, and that it should return at most 15 findings in English. The `rez-plan-review` and `rez-implementation-review` skills both list `Write` in `allowed-tools` and tell the model to save a file under `.plans/`. The runner does not grant `Write`, and the CI prompt forbids writing a review file. The verdict therefore comes only from the structured output.

How the instructions reach the reviewer depends on the backend:

- **Claude** receives them as a file, written to `RUNNER_TEMP/skill-runs/prompts/<skill>-<pid>.md` and passed with `--append-system-prompt-file`. The script deletes the file after all results are collected.
- **Copilot** receives them inline in the `-p` argument, followed by the user prompt and the instruction `Return only JSON matching this schema:` with the schema.

The user prompt is specific to each kind. A plan prompt names the plan path and the ticket, or says the ticket file was not found. An implementation prompt names `changes.diff` (noting truncation), the plan path if it exists, and the ticket path or "No ticket file found."

## Workspace copy and filtering

Each review gets its own copy. `prepareWorkspace` creates a directory under `RUNNER_TEMP/skill-runs` (or the system temp directory when `RUNNER_TEMP` is unset) and copies the PR checkout with `cpSync`. Copying files, instead of using `git archive`, means a PR's `export-ignore` attributes cannot hide files from the reviewer.

The copy filter drops any path where one segment is one of these names:

- `..`, `.git`, `node_modules`, `.claude`, `.github`, `.copilot`, `.mcp.json`, `.env`;
- any name starting with `.env.`.

Symbolic links are also dropped. For `impl` reviews, a `changes.diff` file at the repository root is dropped too, so a PR cannot supply its own diff. The generated diff is written to `changes.diff` afterwards.

After the copy, `writeAgentSettings` writes `.claude/settings.json` with `disableAllHooks`, `disableSkillShellExecution`, `disableBundledSkills`, and the deny rules. The PR's own `.claude` directory is never copied, so this file is the only agent configuration in the workspace.

The deny rules from `denyRules()` block reads of `/proc`, `/sys`, `/dev`, `/etc`, several home-directory secret locations, `.env` files, and the checkout roots given by `GITHUB_WORKSPACE`, `TRUSTED_DIR`, and `PR_DIR`. They also block edits to `.claude` and `.mcp.json`. They are passed twice: in the settings file and as `--settings` for Claude.

The workspace is removed in a `finally` block after the run, unless `KEEP_RUNS` is set. Removal also happens when the reviewer fails or times out, because the cleanup runs in the `finally` block.

## Reviewer execution

Both reviewers return the same shape: `structured`, `subtype`, `model`, `durationMs`, `numTurns`, `costUsd`, and token or credit fields. The script does not branch on the backend after that.

### Claude (`reviewer=claude`)

`runClaude` spawns `claude -p` with `--output-format stream-json --verbose`, `--no-session-persistence`, and `--strict-mcp-config`. When `bare` is set, which the script always does, it adds `--bare` and `--setting-sources ""`. This disables hooks, plugins, MCP, and automatic `CLAUDE.md` loading.

Tool access is limited to `Read,Grep,Glob` through `--tools` and `--allowedTools`. `--disallowedTools` also blocks `Bash`, `WebFetch`, `WebSearch`, `NotebookEdit`, `Task`, and `Agent`. The model, `--max-budget-usd`, and `--json-schema` are set from the run options, and the prompt follows `--`.

The runner reads stream-json events. It takes `structured_output` and the other fields from the final `result` event. It also records tools used, skills invoked, and permission denials. If the process runs past the timeout, it receives `SIGTERM`. If there is no `result` event, `subtype` is `no_result`.

### Copilot (`reviewer=openai`)

`runCopilot` runs the `copilot` binary through `execFile` with a 600-second timeout and `SIGKILL` on timeout. It gives the process a minimal environment: `PATH`, a private `HOME` and `COPILOT_HOME` under `RUNNER_TEMP/skill-runs`, the token, `CI=true`, and `COPILOT_ALLOW_PROCESS_SPAWN=0`.

The arguments limit the tools. `--available-tools view grep glob` and `--allow-tool=read` allow reads. `--deny-tool shell write` and `--deny-url=*` block shell, writes, and network access. `--max-ai-credits` is set from `REVIEW_COPILOT_MAX_CREDITS`. The usage file is read after the run. Its `totalPremiumRequestCost` and `totalAiCredits` values become the artifact's `premiumRequests` and `aiCredits`. `costUsd` is `null` for Copilot.

The `REVIEW_BUDGET_USD` value is not used by the Copilot path. Copilot is capped by credits instead.

## Model selection by label

`reviewModel(reviewer, env)` chooses the model. Each reviver has a configured default and a label map:

| Reviewer | Configured (env, default) | Labels |
| --- | --- | --- |
| claude | `REVIEW_MODEL`, `claude-sonnet-5-5` | `model:haiku` → `claude-haiku-5-5`, `model:sonnet` → `claude-sonnet-5-5`, `model:opus` → `claude-opus-5-5` |
| openai | `REVIEW_MODEL_2`, `gpt-5.3-codex` | `model:gpt-5.3-codex` → `gpt-5.3-codex`, `model:gpt-5.4` → `gpt-5.4` |

The script collects the models for every label in `REVIEW_LABELS` that the reviewer knows. If exactly one distinct model is collected, it wins. If none or several distinct models are collected, the configured model is used. Two labels that map to the same model still count as one. Labels that belong to the other reviver are ignored. The `model` field in the artifact comes from the Copilot run when the backend returns one, and otherwise from this selection.

## Verdict schema and parsing

`schemas/review-verdict.json` defines the output. It requires `verdict`, `summary`, and `findings`, and forbids additional properties. `verdict` is one of `approve`, `changes`, or `reject`. `summary` is 2–3 English sentences. `findings` has at most 15 items. Each item has `severity` (`critical`, `major`, or `minor`), `where` (a `file:line` or plan section, or `null`), and `issue`.

Claude's output is constrained by `--json-schema`, and the script uses `structured_output` as is. Copilot's output is parsed by `parseCopilotVerdict`:

- it scans every balanced `{...}` in stdout, string-aware, and tries the last object first;
- it trims and lowercases `verdict` and each `severity`, and rejects any value outside the enum;
- it requires `summary` and `findings` to be present, and `issue` to be a string;
- it keeps only the first 15 findings;
- if no candidate passes, the result is `null`, and the subtype becomes `Copilot nie zwrócił poprawnego werdyktu JSON`. The first 2000 characters of stdout are logged.

If the reviewer returns no verdict, `review()` sets `verdict` to `error` and `summary` to `Review nie zwróciło werdyktu (<subtype>)`. The findings list is empty.

## Result artifact and exit behavior

Each target produces one object with these fields:

- identity: `kind` (`plan-review` or `impl-review`), `skill`, `target`, `ticket`, `ticketFound`, `reviewer`, `model`;
- outcome: `verdict`, `summary`, `findings`, `findingsBySeverity`;
- cost and usage: `costUsd`, `durationMs`, `premiumRequests`, `aiCredits`, `numTurns`, `inputTokens`, `outputTokens`.

`findingsBySeverity` counts findings by severity. Input tokens include cache-read and cache-creation tokens for Claude.

The script writes `{ "results": [...] }` to the `--json` path with two-space indentation. It also prints one summary line per result, such as `plan-review .plans/REZ-101.md: changes - 2 uwag ($0.1234, 12.3 s)`. Skipped results print their summary. The script does not exit non-zero because of a verdict. Its only explicit failure exit is code 2 for invalid arguments. This matches the note in the toolchain page: a `reject` verdict does not fail the job.

## Skipping

When `--reviewer openai` is used and `COPILOT_GITHUB_TOKEN` is empty, the script sets `skip`. Every target then becomes a result with `verdict` set to `skipped`, `summary` set to `skipped: missing COPILOT_GITHUB_TOKEN`, `findings` empty, `costUsd` `null`, and `durationMs` 0. The script does not compute the diff, copy the workspace, or start Copilot. The workflow passes the token only to the `openai` matrix leg, and passes `ANTHROPIC_API_KEY` only to the `claude` leg.

The skip applies only to the `openai` reviewer. If the Claude leg has no `ANTHROPIC_API_KEY`, the script does not skip. It runs the Claude CLI, which fails, and the result becomes `error`.

## Sequence of one review run

The diagram shows one Claude-backed `impl` run. The plan path differs only in how targets are chosen, and the Copilot path differs only in the runner.

```mermaid
sequenceDiagram
    participant CI as CI review step
    participant AR as agent-review.mjs
    participant WS as Workspace copy
    participant CL as Claude CLI
    participant OUT as Result JSON
    CI->>AR: run with kind reviewer base and head
    AR->>AR: load skill and CI prompt from base checkout
    AR->>AR: compute diff for impl kind
    AR->>WS: copy PR checkout with name filters
    AR->>WS: write agent settings and changes.diff
    AR->>AR: look up ticket file by ID
    AR->>CL: run prompt with read tools and JSON schema
    CL-->>AR: structured verdict or no result
    AR->>WS: delete workspace
    AR->>OUT: write results with verdict and findings
```

Each review run in app-check, from the CI step through the artifact. The workspace is deleted before the artifact is written.

## Invariants and failure modes

- The skill, the CI prompt, the verdict schema, and the script come from the base checkout. The PR's copy of these files is never read as instructions.
- The reviewer sees only the filtered copy. Filenames and symlinks in the reserved list never reach it.
- The verdict is the reviewer's structured output. A missing or invalid output becomes `error` and never a clean verdict.
- Filtering uses exact names. Files such as `foo.env` are not dropped, and `.env` files inside a PR's `app/` directory are dropped by the segment check.
- Plan targets depend on the plan file existing in the checkout. A plan the PR deleted yields no result.
- The impl ticket and plan lookup uppercase the ID. A plan saved under a lowercase name such as `.plans/rez-101.md` is not found on a case-sensitive filesystem, so the prompt says there is no plan.
- Copilot returns `costUsd` as `null`, so cost reporting for `openai` depends on credit fields.
- A timeout gives `subtype` `limit czasu` for Copilot, and a `no_result` error for Claude.

## Configuration and operations

- Claude Code is pinned to `2.1.340` in the workflow, and Copilot CLI to `@github/copilot@1.0.124`. Upgrading either one changes the behavior of the reviewer and should be checked against the tests.
- Budget is controlled by the `REVIEW_BUDGET_USD` repository variable. The default is `0.5`. See [Cost and Limits](../operations/cost-and-limits.md) for the wider budget picture.
- Model overrides use PR labels. A maintainer adds `model:opus` or `model:gpt-5.4`, and the next `synchronize` or `labeled` event reruns the review with that model.
- The verdict vocabulary, the artifact fields, and the report labels are consumed by `app-report.mjs`. Changes to the schema must be matched there. See [Verdicts and Metrics](../concepts/verdicts-and-metrics.md).
- Local runs can point `CLAUDE_BIN` at a stub, and `KEEP_RUNS` keeps the workspace for inspection.

## Tests

The tests in `test/ci-scripts.test.mjs` cover the key runtime behavior:

- `reviewModel` label precedence, including the case where two labels disagree and the configured model is used;
- `parseCopilotVerdict` on fenced JSON, JSON wrapped in prose, and a finding with an invalid severity;
- the Copilot skip, which yields a `skipped` result without a token;
- a plan review run through a fake `claude` binary, which checks that `.claude` is replaced, the ticket path is in the prompt, the plan is present, and `--bare`, `--append-system-prompt-file`, and `--allowedTools Read,Grep,Glob` are passed.

## Related pages

- [CI Scripts Toolchain](ci-scripts-toolchain.md) lists the scripts in the CI path and their exit codes.
- [Claude Code CLI](../integrations/claude-code-cli.md) describes the `claude -p` interface that `lib/claude.mjs` wraps.
- [GitHub Actions and Comments](../integrations/github-actions-and-comments.md) covers how the reports are posted.
- [Plans and Handoff Artifacts](../concepts/plans-and-handoff-artifacts.md) describes `.plans/` files and their naming.
- [Skill Contract](../concepts/skill-contract.md) describes what a review skill must contain.
- [Trust Boundaries](../concepts/trust-boundaries.md) explains why the base checkout is trusted and the PR is not.
