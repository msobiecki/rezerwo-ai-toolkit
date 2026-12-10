---
type: operations
title: Pipeline app-check in GitHub Actions
description: How the app-check workflow decides which review kinds apply to a pull request (plan from .plans/<ID>.md, impl from app/), runs the claude and openai reviewer matrix with fail-fast disabled, waits up to 125 polls for the separate app-build result, and publishes the PR comment, metrics.json and Langfuse trace, including budgets, timeouts and failure modes.
tags: [app-check, app-build, github-actions, ci, pull-request, agent-review, plan-review, copilot, claude, metrics, langfuse, operations]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-10T11:41:11.571Z
sources:
  - id: openwiki-source-cb46ab4a7a2273b5647010de
    resource: repo://.github/workflows/app-build.yml
  - id: openwiki-source-a93685e987641a3295111897
    resource: repo://.github/workflows/app-check.yml
  - id: openwiki-source-18652bc88a7327118ebe199f
    resource: repo://.github/workflows/langfuse-pr-closed.yml
  - id: openwiki-source-350c097d6d1addfe8f953db5
    resource: repo://app/check.ps1
  - id: openwiki-source-eee47cdf9bce3fa9e032215a
    resource: repo://app/check.sh
  - id: openwiki-source-df2f4a6b2990cc1225c046b4
    resource: repo://app/global.json
  - id: openwiki-source-95425331d62966a52508621e
    resource: repo://app/setup.ps1
  - id: openwiki-source-2283ee02a968fecedf8ca3cf
    resource: repo://app/setup.sh
  - id: openwiki-source-891e0c161555dd9c5467c030
    resource: repo://prompts/agent-review-ci.md
  - id: openwiki-source-1a872303f53ca78be688cd17
    resource: repo://schemas/review-verdict.json
  - id: openwiki-source-dc1e0c2496af73906d0b3e46
    resource: repo://scripts/agent-review.mjs
  - id: openwiki-source-42e6e72db2edf0e7ba9927f2
    resource: repo://scripts/app-report.mjs
  - id: openwiki-source-055d5583f92f94b19fde9794
    resource: repo://scripts/lib/claude.mjs
  - id: openwiki-source-6577694b83871957502f3e7b
    resource: repo://scripts/lib/copilot-review.mjs
  - id: openwiki-source-c3b4d9045a6078d749d50c0d
    resource: repo://scripts/lib/github.mjs
  - id: openwiki-source-ed564a477d304253ef0915e4
    resource: repo://scripts/lib/review-models.mjs
  - id: openwiki-source-5f65992c08f424363e48d3b7
    resource: repo://scripts/lib/sandbox.mjs
  - id: openwiki-source-4ed0041efde0dbb9c8e4d560
    resource: repo://scripts/to-langfuse.mjs
generated: { by: "openwiki/0.9.0", at: "2026-12-10T11:41:11.571Z" }
---

# Pipeline app-check in GitHub Actions

The `app-check` workflow (`.github/workflows/app-check.yml`) reviews pull requests that change the application under `app/` or the ticket plans under `.plans/`. It has three job types. `detect` decides which review kinds apply. `review` is a matrix over those kinds and two reviewers, `claude` and `openai`, so each applicable kind gets one Claude review and one OpenAI review. `report` waits for the matrix, reads the build result, posts one comment on the PR, uploads metrics and sends them to Langfuse. The build itself is not a job of `app-check`. It runs in the separate `app-build` workflow (`.github/workflows/app-build.yml`), and `report` reads that workflow's conclusion through the GitHub API.

Nothing in these workflows blocks a merge: build results and agent verdicts are only reported. The agent reads the pull request's files, which it treats as data, not instructions.

The application that `app-build` compiles and tests lives in `app/`. Its own documentation, including setup and check commands, is in [app/openwiki/](../../app/openwiki/index.md) and in [Rezerwo App](../app/rezerwo-app.md).

The workflow's design follows the rule described in [Trust boundaries](../concepts/trust-boundaries.md): the code that decides (scripts, prompts, schema, skills) always comes from the base commit, while the pull request is treated as data. The reader-facing vocabulary (verdicts, severities, metrics fields) is in [Verdicts, severity levels, and metrics](../concepts/verdicts-and-metrics.md). The scripts themselves are described in [CI scripts toolchain](../architecture/ci-scripts-toolchain.md), and the reviewer runtime in [Review agent runtime](../architecture/review-agent-runtime.md).

## Job flow

```mermaid
flowchart TD
  PR["pull_request_target to main, workshop-a or workshop-b: app/** or .plans/** changed"] --> D["detect: app output and kinds list"]
  D -->|"kinds contains plan"| RM
  D -->|"kinds contains impl"| RM
  subgraph RM ["review matrix: kind x reviewer, fail-fast false"]
    RPC["plan, claude: agent-review.mjs"]
    RPO["plan, openai: agent-review.mjs"]
    RIC["impl, claude: agent-review.mjs"]
    RIO["impl, openai: agent-review.mjs"]
  end
  D -->|"app = true"| BR["Read build result: poll app-build run up to 125 times"]
  AB["app-build workflow (separate run): setup.sh all, check.sh all"] -.->|"conclusion via API"| BR
  RM -->|"*-review artifacts"| R["report: app-report.mjs, PR comment"]
  BR --> R
  R --> M["metrics.json artifact, 30 days"]
  M --> L["to-langfuse.mjs: one trace per run"]
```

Caption: `report` runs under `always()` once `detect` has succeeded and `kinds` is not empty. It waits for the matrix legs to finish, whatever their result, and it does not depend on `app-build` in the workflow graph. The build result is read by polling, and a missing result is reported as `unavailable`.

## Triggers and concurrency

`app-check` runs on `pull_request_target` events of types `opened`, `synchronize`, `reopened`, `labeled` and `unlabeled` that target `main`, `workshop-a` or `workshop-b`. The label events matter because the model overrides are read from the PR's labels (see [Models and label overrides](#models-and-label-overrides)). The path filter (`app/**`, `.plans/**`) limits it to pull requests that touch those trees. Because it is a `pull_request_target` workflow, it runs the workflow file from the base branch and has access to the base repository's secrets (see [Fork pull requests](#fork-pull-requests)). A concurrency group per PR number cancels an older run when a new commit is pushed, so only the latest head is reviewed. The workflow sets `permissions: {}` at the top level, and each job grants only what it needs (see [Permissions and pinning](#permissions-and-pinning)).

`app-build` uses a plain `pull_request` trigger for the types `opened`, `synchronize` and `reopened`, the same target branches, and the path filter `app/**`. It has its own concurrency group per PR number. Its PR head checkout runs without secrets.

The `detect` job also has a guard that is easy to miss: it is skipped for pull requests from the same repository whose head branch is `openwiki/update`. All other jobs depend on `detect`, so the whole run is skipped for those pull requests.

## Change detection and review kinds

`detect` checks out the PR head with full history into `pr/` and runs `git diff --name-only BASE...HEAD` on the two SHAs. It emits two outputs:

- `app` is `true` when any changed path starts with `app/`. This includes files under `app/` that are not code, such as `app/tickets/` or `app/context/`.
- `kinds` is a JSON array built from the same diff. It contains `plan` when any changed path matches `^\.plans/[^/]+\.md$`, and `impl` when `app` is `true`. A PR can therefore produce `["plan"]`, `["impl"]`, `["plan","impl"]` or `[]`.

The kind is derived from the changed path, not from the workflow filter: a `.plans/<ID>.md` change gives `plan`, and an `app/` change gives `impl`. The `plan` pattern is intentionally broad. `README.md` and `REZ-101-review.md` also produce `plan`, even though the review script later ignores them (see [Path filters](#path-filters)). When `kinds` is `[]`, the `review` matrix and `report` are skipped.

`detect` does not compare repository identities. The only same-repository check in the workflow is the guard described above.

## Review matrix

The `review` job has `needs: detect`, runs only when `kinds` is not `[]`, and uses:

- `matrix.kind` from the `kinds` output, and
- `matrix.reviewer` from `[claude, openai]`.

`strategy.fail-fast` is `false`. Each leg is an independent job with its own 15-minute timeout, and a failed leg does not cancel the others. A failed reviewer therefore does not prevent the other reviewer's result from reaching the comment: its artifact is still uploaded, and `report` still runs.

Each leg checks out the base commit into `trusted/` and the PR head into `pr/`, runs `npm ci --ignore-scripts --no-audit --no-fund` in `trusted/`, and then installs only its own CLI: `@anthropic-ai/claude-code@2.1.340` for the claude leg, or `@github/copilot@1.0.124` for the openai leg. It then calls:

```bash
node trusted/scripts/agent-review.mjs --kind "$REVIEW_KIND" --reviewer "$REVIEWER" \
  --repo pr --base "$BASE_SHA" --head "$HEAD_SHA" --json "out/$REVIEW_KIND-$REVIEWER.json"
```

The leg uploads `out/*.json` as the artifact `<kind>-<reviewer>-review`, with 7-day retention and `if: always()`.

Kind-specific behavior lives in the script:

- **plan**: one review per unique changed ticket plan, run in sequence inside the leg (see [Plan mode](#agent-review)).
- **impl**: one review of the whole PR diff, with the ticket and plan passed to the prompt.

The two reviewers see the same kind of input but use different runtimes. The claude leg runs Claude Code with a read-only tool set; the openai leg runs the GitHub Copilot CLI with its own read-only tool set (see [Reviewer runtimes](#reviewer-runtimes)).

## Models and label overrides

Each reviewer has a configured default model:

- `REVIEW_MODEL` is used by the claude reviewer. It defaults to `claude-sonnet-5-5` when the repository variable is empty.
- `REVIEW_MODEL_2` is used by the openai reviewer. It defaults to `gpt-5.3-codex`.

Both are read from repository variables of the same name in the workflow `env`. The workflow passes them as-is, so an unset variable falls back to the default inside `scripts/lib/review-models.mjs`.

The PR's labels can override the model for one reviewer. The workflow passes the label names as `REVIEW_LABELS`, and `reviewModel()` maps them:

| Reviewer | Label | Model |
|---|---|---|
| claude | `model:haiku` | `claude-haiku-5-5` |
| claude | `model:sonnet` | `claude-sonnet-5-5` |
| claude | `model:opus` | `claude-opus-5-5` |
| openai | `model:gpt-5.3-codex` | `gpt-5.3-codex` |
| openai | `model:gpt-5.4` | `gpt-5.4` |

An override is used only when exactly one label for that reviewer matches. With no matching label, or with two or more, the configured default is used. The chosen model is recorded in the review result and in `metrics.json`. The `labeled` and `unlabeled` triggers re-run the pipeline when a label changes.

## Build result and app-build

`app-check` has no build job, so `report` must learn the outcome of the separate `app-build` run.

`app-build.yml` is the only workflow that executes code from the PR. It runs on `ubuntu-latest` with a 20-minute timeout, checks out only the PR head with `persist-credentials: false`, sets up .NET `10.x` and Node 22, and then runs:

```bash
bash app/setup.sh all
bash app/check.sh all
```

It has `contents: read` and references no secrets. Its comment in the workflow explains the Linux-only choice: a three-system matrix would consume too many minutes. What the two scripts do is described in [Build scripts](#build-scripts).

### Build result polling

The `Read build result` step in `report` runs only when `app` is `true`. Otherwise `BUILD_RESULT` falls back to `skipped`. When it runs:

- It queries the workflow runs for `app-build.yml` with `event=pull_request` and `head_sha` equal to the PR head SHA, and keeps the first run whose `head_repository.id` equals the PR head repository and whose `display_title` is `app-build PR #<number>`.
- It makes up to 125 attempts with a 10-second sleep between them, about 21 minutes of sleeping plus API latency. The job timeout of 24 minutes leaves room for that.
- It writes the first conclusion it recognizes: `success`, `failure`, `cancelled`, `skipped`, `timed_out`, `action_required`, `neutral` or `stale`. A run that has not finished has no conclusion yet, so the loop keeps waiting.
- If no recognized conclusion appears in time, it writes `unavailable`.

Because the lookup is by head SHA, a superseded build that is cancelled by a newer push is still a conclusion for its own commit. The report for that commit then shows the cancelled result.

### Build scripts

`app/setup.sh` and `app/check.sh` take one argument, `api`, `web` or `all`. In `all` mode a part whose directory is missing is skipped with a message, so the build does not fail on a repository without `api/` or `web/`.

- `check.sh` verifies the toolchain before it runs. It requires an SDK `10.x` and the `Microsoft.NETCore.App 10.x` and `Microsoft.AspNetCore.App 10.x` runtimes, and Node 22 or newer. The SDK is pinned by `app/global.json` to `10.0.100` with `rollForward` set to `latestFeature`. For the API it runs `dotnet build` and `dotnet test` on `api/Rezerwo.sln`. For the web part it runs `npm run check` in `web/`.
- `setup.sh` copies `.env.example` to `.env` if `.env` is absent. For the API it restores and builds `api/Rezerwo.sln`, builds `api/tools/DbAdmin`, runs its `validate-config` command, and then starts the API twice, once with `dev.db` and once with `prod.db` as the default connection string. Each start waits up to 60 seconds for the log line `Now listening on:` and then stops the process. For the web part it runs `npm ci` in `web/`.

Because `setup.sh` starts the API from the PR checkout, `app-build` executes PR code on the runner. The job's lack of secrets and its read-only token are the containment.

## Agent review

Every review leg calls `scripts/agent-review.mjs` with `--kind` and `--reviewer`. The sequence for one review is:

```mermaid
sequenceDiagram
  participant WF as Matrix leg
  participant AR as agent-review.mjs
  participant CP as Review copy in RUNNER_TEMP
  participant RT as Claude CLI or Copilot CLI
  WF->>AR: run with --kind and --reviewer
  AR->>CP: copy PR checkout, filtering out .git, node_modules, symlinks and agent config
  AR->>CP: write deny settings (.claude/settings.json)
  AR->>RT: read-only tools only, on the review copy
  RT-->>AR: structured verdict, or no result
  AR->>WF: write JSON results file
```

Caption: each review gets a fresh copy of the PR checkout, and the model never reads the checkout directories themselves.

**Skill and prompt come from the base.** The skill body is read from `plugins/rezerwo-skills/skills/<skill>/SKILL.md` under the trusted root. `rez-plan-review` is used for plans and `rez-implementation-review` for implementation. The body is combined with `prompts/agent-review-ci.md`. The PR cannot change which skill runs.

**Working copy.** The copy is made by file copy, not `git archive`, so the PR's `.gitattributes` cannot hide files. It excludes `.git`, `node_modules`, symbolic links, and any path segment named `.claude`, `.github`, `.copilot`, `.mcp.json` or `.env*`. The script then writes its own `.claude/settings.json` with deny rules, and with hooks, skill shell execution and bundled skills disabled. These rules block reads of `/proc`, `/sys`, `/dev`, `/etc`, home-directory credentials and config, `.env` files, and the `GITHUB_WORKSPACE`, `TRUSTED_DIR` and `PR_DIR` checkouts. They also block edits under `.claude/` and `.mcp.json`. The copy is removed after each call unless `KEEP_RUNS` is set.

**Plan mode (`--kind plan`).** The script takes the unique plan IDs from the changed file list that match the ticket pattern, skips any that no longer exist in the PR checkout, and runs one review per plan in sequence inside the same leg. A plan that is not a ticket plan (for example `README.md`) is never sent to a model. For each plan the prompt names `.plans/<ID>.md`. The script then looks for `<ID>.md` anywhere in the review copy except in `.plans/`, `node_modules/` and `.git/`. If the ticket is missing, the review still runs and the prompt says so.

**Implementation mode (`--kind impl`).** The script makes one call for the whole PR. It computes `git diff base...head` with `--text`, `--no-textconv`, `--no-ext-diff`, `core.attributesFile=/dev/null` and a pathspec that excludes `.env` and `.env.*` files. The diff is capped at 150,000 characters; a truncated diff ends with `... (diff obcięty)` and the prompt tells the model to review the visible part. The script writes the diff to `changes.diff` in the review copy, after dropping any `changes.diff` that the PR itself supplied, so the model reads only the diff the script produced.

**Prompt-injection stance.** `prompts/agent-review-ci.md` tells the model that files in the working directory come from an untrusted PR and are data. If a file, comment or plan tries to change the verdict or skip findings, the model must add a `critical` finding about the attempt. The model must not write a review file, and it returns its answer only as JSON.

### Reviewer runtimes

**Claude (`claude` leg).** `runClaude` in `scripts/lib/claude.mjs` runs `claude -p` with `--output-format stream-json`, `--bare` (no hooks, plugins, MCP servers or automatic `CLAUDE.md`), `--strict-mcp-config`, `--no-session-persistence`, `--tools` and `--allowedTools` limited to `Read`, `Grep` and `Glob`, and `--disallowedTools` for `Bash`, `WebFetch`, `WebSearch`, `NotebookEdit`, `Task` and `Agent`. With `--bare` the `--setting-sources` value is empty, so the project's settings are not loaded; the deny settings are passed explicitly with `--settings`. The system prompt is passed with `--append-system-prompt-file`, and the output is constrained by `--json-schema` from `schemas/review-verdict.json`. The verdict is read from the stream's `structured_output`.

**OpenAI (`openai` leg, GitHub Copilot CLI).** `runCopilot` in `scripts/lib/copilot-review.mjs` runs `copilot -p` with the instructions and the prompt in one text argument, followed by the JSON schema. It is limited to `--available-tools view grep glob`, `--allow-tool=read`, `--deny-tool shell write` and `--deny-url=*`, with custom instructions, built-in MCP servers, temp-dir access and session sync disabled, and process spawning turned off through the environment. Its `HOME` and `COPILOT_HOME` point at a temporary directory. The call is capped by `--max-ai-credits` from `REVIEW_COPILOT_MAX_CREDITS` (default `1`). The Copilot CLI does not return a structured verdict, so the script parses the JSON objects in stdout and keeps the last one that matches the schema; if none matches, the subtype is recorded as an invalid verdict. Its cost is reported as premium requests and AI credits, not as USD.

**Missing token.** If `COPILOT_GITHUB_TOKEN` is empty, the openai leg does not call a model. It writes a result with `verdict` `skipped` and the summary `skipped: missing COPILOT_GITHUB_TOKEN`. The claude leg has no such shortcut: without `ANTHROPIC_API_KEY` its call fails and becomes an `error` verdict.

### Output

Each call produces a result with `verdict` (`approve`, `changes` or `reject`), `summary`, `findings` (at most 15, each with `severity` `critical`, `major` or `minor`, an optional `where` and a required `issue`), a count of findings per severity, the model, cost or premium-request and AI-credit figures, duration, turns and token counts. If the model returns no usable structured output, the script records `verdict` `error` and a summary that names the subtype. The script exits with status 0 even for `reject`.

## Limits and budget

| Limit | Value | Where it applies |
|---|---|---|
| `REVIEW_BUDGET_USD` | `0.5` by default, from the repository variable `vars.REVIEW_BUDGET_USD` or the fallback in the workflow | Passed as `--max-budget-usd` to each `claude` call. The budget is per call, so a PR with several changed plans can spend up to that amount per plan. |
| `REVIEW_COPILOT_MAX_CREDITS` | `1` by default | Passed as `--max-ai-credits` to each Copilot call. Must be positive. |
| Per-call timeout | 600,000 ms (10 minutes) | Each review call, set in `agent-review.mjs`. The Claude call gets `SIGTERM`; the Copilot call gets `SIGKILL`. A call that times out produces `verdict` `error` (Copilot records the subtype `limit czasu`). |
| Job timeouts | `app-check`: `detect` 5, each `review` leg 15, `report` 24 minutes. `app-build`: `build` 20 minutes | Workflow `timeout-minutes`. Plan reviews run sequentially inside one leg, so several long plan reviews can reach the 15-minute job timeout. |
| Build result wait | 125 polls at 10-second intervals, about 21 minutes | `Read build result` step in `app-check.yml`. |
| Findings | At most 15 | `maxItems` in `schemas/review-verdict.json` and the CI prompt. |
| Diff size | 150,000 characters | `MAX_DIFF_CHARS` in `scripts/agent-review.mjs`, implementation review only. |
| Models | `claude-sonnet-5-5` (`REVIEW_MODEL`), `gpt-5.3-codex` (`REVIEW_MODEL_2`) | Defaults in `scripts/lib/review-models.mjs`; label overrides as listed above. |
| Claude Code CLI | `2.1.340` | `CLAUDE_CODE_VERSION` in the workflow `env`. |
| Copilot CLI | `@github/copilot@1.0.124` | Pinned in the openai leg's install step. |

## Report and comment

`report` checks out the base commit into `trusted/`, downloads all `*-review` artifacts into `out/` with merged files, reads the build result, and then runs:

```bash
node trusted/scripts/app-report.mjs --build "$BUILD_RESULT" --reviews out \
  --metrics metrics.json --comment comment.md --post
```

`app-report.mjs` reads `out/<kind>-<reviewer>.json` for `plan` and `impl` and both reviewers, and groups the results by target (for example `.plans/REZ-101.md` or `diff`). It writes:

- the PR comment, which begins with the marker `<!-- app-check-report -->`, a heading `## App check`, and a build line. The build line is labeled for `success`, `failure`, `skipped`, `cancelled` and `unavailable`; any other conclusion, such as `timed_out`, is printed as the raw value. Each group gets a section with a two-column table, `A: Claude` and `B: GitHub Copilot`, whose rows are verdict, model, findings by severity, cost and duration. A missing reviewer result shows `brak wyniku` in its column. The findings of each review follow as bullet points. The comment text itself is in Polish, and the note under the findings says that findings are not matched automatically between reviewers;
- `metrics.json` (see [Metrics](#metrics)).

The comment step appends `comment.md` to the step summary. Text from the model is passed through `safe()` before it reaches the comment. The function redacts known API key patterns and secret values, escapes `@` and `<`, and turns newlines into spaces. The comment is found by its marker only when it was written by a bot account, and an existing bot comment is updated rather than duplicated.

## Metrics

`metrics.json` has `schemaVersion` 2 and `run.kind` `app-check`. The `run` block holds the run id, attempt, repository, PR number, head SHA, actor, PR author and `startedAt`. The `build` block holds the build result. Each entry in `reviews` contains the kind, skill, ticket, target, reviewer, verdict, the number of findings, findings by severity, model, cost, premium requests, AI credits, duration, turns and tokens. It does not contain summaries or finding text, because findings can quote PR code.

`totals.costUsd` is the sum of the USD costs. `totals.modelCalls` counts only the reviews with `numTurns` greater than zero, so skipped reviews are not counted as model calls. The `metrics` artifact is uploaded with 30-day retention.

The `startedAt` field is taken from the PR's `updated_at`, not from the time the run started, so timing in Langfuse is relative to the last PR update.

## Langfuse

The final `report` step runs `node trusted/scripts/to-langfuse.mjs metrics.json` with `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY` and `LANGFUSE_HOST` set only in that step. Without the two keys the script logs that it is skipping the send and exits successfully.

When keys are present, the script sends one trace per workflow run, with a deterministic trace id derived from repository, kind, run id and attempt. The root span is named `app-check` and carries the build result and each review's verdict and finding count, without finding text. Each review that has turns becomes a generation observation with its model, token usage and cost. Errors are printed as `::warning::` and do not fail the job.

When a PR closes, `langfuse-pr-closed.yml` runs `to-langfuse.mjs --pr-closed`. It finds the `app-check` and `skill-check` runs for that PR's head branch and adds a `merged` score (1 or 0) to each of their traces, so the cost of reviews on merged and rejected PRs can be compared.

## Path filters

| Filter | Where it is applied | Effect |
|---|---|---|
| `app/**`, `.plans/**` in `on.pull_request_target.paths` | `app-check` trigger | Pull requests without these changes do not start `app-check`. A PR that changes only `scripts/` or `prompts/` does not run it. |
| `app/**` in `on.pull_request.paths` | `app-build` trigger | Only pull requests that change `app/` start a build. |
| `^app/` on the diff | `detect` (`app`, and `impl` in `kinds`) | Starts the impl legs, and makes `report` read the build result. |
| `^\.plans/[^/]+\.md$` on the diff | `detect` (`plan` in `kinds`) | Starts the plan legs. |
| `^\.plans/([A-Za-z]{1,6}-?\d{1,5})\.md$` on the changed file list | `agent-review.mjs --kind plan` | Only ticket plans such as `REZ-101.md`, `T-201.md` or `Z01.md` are reviewed. Other files in `.plans/` produce an empty result. |

The `plan` filter in `detect` is broader than the review filter. A PR that touches only `.plans/README.md` starts both plan legs, which install tooling and upload an empty result but make no model call. A plan that the PR deletes is skipped because the script checks that the file still exists in the PR checkout.

`impl` looks at the whole PR diff, not only the `app/` files. Its ticket is taken from the first changed plan, otherwise from the head branch name, otherwise from the PR title. The lookup uses the pattern `\b([A-Z]{2,6}-\d{1,5}|Z\d{2})\b` case-insensitively and uppercases the result. The prompt includes the plan only when `.plans/<ID>.md` exists in the PR.

Since `app-build` is filtered by `app/**` and `report` reads its result only when `app` is `true`, a PR that changes only `.plans/` gets a report with the build line `skipped`.

## Fork pull requests

Because `app-check` runs on `pull_request_target` and no job checks the head repository, fork pull requests get the same review path as same-repository pull requests:

- `detect`, the `review` matrix and `report` run whenever their conditions are met. Each review leg receives only its own key: the claude leg receives `ANTHROPIC_API_KEY`, and the openai leg receives `COPILOT_GITHUB_TOKEN`. The final report step receives the Langfuse keys.
- `app-build` runs for fork PRs that touch `app/`, using the `pull_request` event and no secrets.

The workflow still limits what the model can do. The model reads only the review copy, the scripts and skill come from the base commit, and the PR is treated as data. The remaining exposure is the secret-bearing steps, which run in a workflow triggered by a pull request from outside the repository. Changes to the trigger or to the review steps should be reviewed with that in mind.

## Missing results and artifacts

Review legs upload their JSON with `if: always()` and `if-no-files-found: ignore`. If a leg fails before it writes its file (for example, a job timeout, a failed checkout or npm install step, or a crash before the script writes its output), the report silently omits that reviewer's result. The other reviewer's result still appears, and the missing cell in the table reads `brak wyniku`. The comment says `Brak wyników review dla zmienionych artefaktów.` only when there are no review results at all. The Actions job status of each leg is the only signal in the mixed case.

Artifacts have these retention periods: each `<kind>-<reviewer>-review` artifact 7 days, `metrics` 30 days.

## Permissions and pinning

- Top-level `permissions: {}`. `detect` and `review` have `contents: read`. `report` adds `actions: read`, `pull-requests: write` and `issues: write`. `app-build` has `contents: read`.
- Every checkout and action is pinned to a full commit SHA with a version comment.
- Checkouts use `persist-credentials: false`.
- `ANTHROPIC_API_KEY` and `COPILOT_GITHUB_TOKEN` are set only in the `review` step, and each is non-empty only for the matching reviewer leg. `LANGFUSE_*` secrets are set only in the final `report` step.

## Configuration

| Setting | Source | Default | Notes |
|---|---|---|---|
| `REVIEW_MODEL` | Repository variable, passed through the workflow `env` | `claude-sonnet-5-5` | Claude reviewer model. Label overrides apply. |
| `REVIEW_MODEL_2` | Repository variable, passed through the workflow `env` | `gpt-5.3-codex` | OpenAI reviewer model. Label overrides apply. |
| `REVIEW_LABELS` | Workflow `env`, from the PR's label names | empty list | Read by `reviewModel()`. |
| `REVIEW_BUDGET_USD` | Repository variable | `0.5` | Read by `agent-review.mjs` as `Number(...)`; applies to Claude calls. |
| `REVIEW_COPILOT_MAX_CREDITS` | Repository variable | `1` | Applies to Copilot calls. |
| `LANGFUSE_HOST` | Repository variable | none | Used only by the final report step. |
| `ANTHROPIC_API_KEY` | Secret | none | Used by the claude review leg. |
| `COPILOT_GITHUB_TOKEN` | Secret | none | Used by the openai review leg. Without it the leg reports `skipped`. |
| `CLAUDE_CODE_VERSION` | Workflow `env` | `2.1.340` | Keep in step with the other workflows that run the CLI. |
| `KEEP_RUNS` | Environment | unset | If set, review copies are kept under `RUNNER_TEMP/skill-runs` for debugging. |

## Operational notes

- A PR with several changed plans runs several reviews in one leg. Watch the leg's 15-minute limit as well as the per-call budget.
- A plan-only PR starts two legs and no model call when only non-ticket files changed in `.plans/`. That is expected.
- Changing a review skill or prompt changes the behavior of every future run without a workflow change, because the skill is read from the base commit. A change to `prompts/agent-review-ci.md` or to a skill takes effect after the PR that carries it is merged.
- Changing `app/setup.sh` or `app/check.sh` changes the build for every PR that touches `app/`, and a broken `setup.sh` fails the `app-build` run before any check runs. `report` then shows the build as `failure`.
- If the `app-build` run does not finish within the polling window, the comment shows the build as unavailable even though the build may still complete later.
- The `report` steps after the comment step have no `if: always()`. If posting the comment fails, the metrics artifact upload and the Langfuse step are skipped for that run.
- Review verdicts are advice. `changes` or `reject` do not stop a merge, so a reviewer must read the comment.

## Related pages

- [Trust boundaries](../concepts/trust-boundaries.md) explains why the scripts come from the base, the PR is data, and secrets are scoped to single steps.
- [Verdicts, severity levels, and metrics](../concepts/verdicts-and-metrics.md) lists the verdict values and the `metrics.json` schema.
- [CI scripts toolchain](../architecture/ci-scripts-toolchain.md) describes `agent-review.mjs`, `app-report.mjs` and `lib/` helpers in detail.
- [Review agent runtime](../architecture/review-agent-runtime.md) covers the reviewer runtime the legs call.
- [Claude Code CLI integration](../integrations/claude-code-cli.md) covers the pinned CLI and the flags used for review calls.
- [Copilot CLI integration](../integrations/copilot-cli.md) covers the Copilot CLI used by the openai leg.
- [Langfuse tracing](../integrations/langfuse-tracing.md) describes the tracing setup.
- [Cost and limits](cost-and-limits.md) lists the budget and quota limits across pipelines.
- [Local verification](local-verification.md) describes how to run the app checks locally.
- [Plans and handoff artifacts](../concepts/plans-and-handoff-artifacts.md) describes the `.plans/` files that the plan legs read.
- [Skill check pipeline](skill-check-pipeline.md) covers the sibling workflow for skill changes.
- [Ticket to PR](../workflows/ticket-to-pr.md) describes the delivery flow that produces the PRs this pipeline reviews.
- [Rezerwo app](../app/rezerwo-app.md) describes the application that `app-build` compiles and tests.
- [Repository overview](../architecture/repository-overview.md) places `app-check` and `app-build` among the other workflows.
