---
type: operations-reference
title: Cost and limits
description: Reference for every USD budget, timeout, model default, concurrency setting and size threshold that bounds cost and run time in the skill-check, app-check and OpenWiki CI workflows, with the default value, where it is set, and what happens when it is exceeded.
tags: [ci, cost, budget, limits, timeouts, claude-code, eval, openwiki, github-actions]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-10T11:41:11.571Z
sources:
  - id: openwiki-source-cb46ab4a7a2273b5647010de
    resource: repo://.github/workflows/app-build.yml
  - id: openwiki-source-a93685e987641a3295111897
    resource: repo://.github/workflows/app-check.yml
  - id: openwiki-source-6d3ac2bdfb0e76882a670989
    resource: repo://.github/workflows/openwiki.yml
  - id: openwiki-source-b27de6cbc17c225c5a526564
    resource: repo://.github/workflows/skill-check.yml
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
  - id: openwiki-source-ba916ab094314f1f0c341910
    resource: repo://scripts/lint-skill.mjs
  - id: openwiki-source-5d66e8fa3bd62d04bbf8c798
    resource: repo://scripts/openwiki/node_modules/openwiki/dist/config/constants.js
  - id: openwiki-source-b9219e1abc7e176bf422726c
    resource: repo://scripts/run-eval.mjs
  - id: openwiki-source-b0e34df01d3fb0a99df0ea6e
    resource: repo://scripts/security-review.mjs
generated: { by: "openwiki/0.9.0", at: "2026-12-10T11:41:11.571Z" }
---

# Cost and limits

This page lists the numbers that control what a CI run may spend and how long it may take. Every USD figure here is a cap, not a cost estimate: it is the most a given call or run is allowed to spend, and actual spend is usually lower. It covers the automated pipelines that call a model: [skill-check](skill-check-pipeline.md), [app-check](app-check-pipeline.md) and [OpenWiki generation](openwiki-generation.md). The separate `app-build` workflow runs for app pull requests too, but it calls no model and has no USD budget. Most values have a hard-coded fallback in a script, and a few can be overridden with repository variables in the workflow. Read the tables as "default, where it is set, and what the code does when the limit is hit".

Operating rule: every security check, eval and agent review calls a paid model. Evals are not opt-in. The skill-check `eval` job runs for every PR that changes a skill, so the per-skill eval budget is the main per-PR spend control.

## Limit reference

One table for every cap, timeout and size limit. The detail sections below explain the behaviour when each one is reached.

| Limit | Default | Variable | Source file |
| --- | --- | --- | --- |
| Eval total budget per skill (`EVAL_BUDGET_USD`) | 2 USD | `vars.EVAL_BUDGET_USD` (workflow fallback `'2'`) | `.github/workflows/skill-check.yml`; fallback in `scripts/run-eval.mjs` |
| Eval per-agent-run budget (`EVAL_CASE_BUDGET_USD`) | 0.5 USD | `vars.EVAL_CASE_BUDGET_USD` (workflow fallback `'0.5'`) | `.github/workflows/skill-check.yml`; fallback in `scripts/run-eval.mjs` |
| Eval judge cap | 0.2 USD | none (constant) | `scripts/run-eval.mjs` |
| Security review budget | 0.3 USD per skill | `SECURITY_BUDGET_USD`, not forwarded by the workflow | `scripts/security-review.mjs` |
| Agent review budget (Claude reviewer) | 0.5 USD per call | `vars.REVIEW_BUDGET_USD` (workflow fallback `'0.5'`) | `.github/workflows/app-check.yml`; fallback in `scripts/agent-review.mjs` |
| Agent review credits (Copilot reviewer) | 1 AI credit per call | `vars.REVIEW_COPILOT_MAX_CREDITS` (workflow fallback `'1'`) | `.github/workflows/app-check.yml`; fallback in `scripts/lib/copilot-review.mjs` |
| Agent review call timeout | 600 s | none (constant `TIMEOUT_MS`) | `scripts/agent-review.mjs` |
| Eval judge call timeout | 120 s | none (constant) | `scripts/run-eval.mjs` |
| Security review call timeout | 180 s | none (constant) | `scripts/security-review.mjs` |
| Default CLI call timeout (eval candidate and reference runs) | 300 s | none (`runClaude` default) | `scripts/lib/claude.mjs` |
| Review diff size (implementation review) | 150 000 characters | none (constant `MAX_DIFF_CHARS`) | `scripts/agent-review.mjs` |
| Review findings per verdict | 15 | none (`maxItems` and prompt text) | `schemas/review-verdict.json`; `prompts/agent-review-ci.md` |
| OpenWiki page concurrency | 8 | literal `OPENWIKI_PAGE_CONCURRENCY: "8"` in the workflow | `.github/workflows/openwiki.yml` |
| OpenWiki generation job timeout | 60 min | none (`timeout-minutes`) | `.github/workflows/openwiki.yml` |
| Skill-check eval job timeout | 30 min | none (`timeout-minutes`) | `.github/workflows/skill-check.yml` |
| App-check review job timeout | 15 min | none (`timeout-minutes`) | `.github/workflows/app-check.yml` |
| App-check report job timeout | 24 min | none (`timeout-minutes`) | `.github/workflows/app-check.yml` |

Eval budget is checked before each case, so once the running total reaches `EVAL_BUDGET_USD`, the remaining cases of that skill are skipped.

## Models and tool versions

| Setting | Default | Where it is set | Used by |
| --- | --- | --- | --- |
| `EVAL_MODEL` | `claude-sonnet-5-5` | fallback in `scripts/run-eval.mjs`; not set in workflows | candidate and reference runs of each eval case |
| `EVAL_JUDGE_MODEL` | `claude-haiku-5-5` | fallback in `scripts/run-eval.mjs`; not set in workflows | blind A/B judge call |
| `SECURITY_MODEL` | `claude-sonnet-5-5` | fallback in `scripts/security-review.mjs`; not set in workflows | skill safety review |
| `REVIEW_MODEL` | `claude-sonnet-5-5` | `vars.REVIEW_MODEL` forwarded by `app-check.yml`; fallback in `scripts/lib/review-models.mjs` | Claude plan and implementation review |
| `REVIEW_MODEL_2` | `gpt-5.3-codex` | `vars.REVIEW_MODEL_2` forwarded by `app-check.yml`; fallback in `scripts/lib/review-models.mjs` | Copilot plan and implementation review |
| `OPENWIKI_MODEL_ID` | `claude-haiku-5-5` | `vars.OPENWIKI_MODEL_ID` with fallback in `.github/workflows/openwiki.yml` | OpenWiki page generation |
| `CLAUDE_CODE_VERSION` | `2.1.340` | `env` block of `skill-check.yml` and `app-check.yml` | global `@anthropic-ai/claude-code` install |

The Claude Code CLI is pinned to 2.1.340 only in the two PR-check workflows. `app-build.yml` and the OpenWiki workflow do not install it. The `app-check` review job also installs `@github/copilot@1.0.124` for the OpenAI-side reviewer. OpenWiki installs its own packages from the `scripts/openwiki` lockfile and calls the Anthropic provider directly.

Review models can be changed per PR with labels. `scripts/lib/review-models.mjs` maps `model:haiku`, `model:opus` and `model:sonnet` to Claude models, and `model:gpt-5.3-codex` and `model:gpt-5.4` to Copilot models. A label applies only when exactly one label of that reviewer's family is present; otherwise `REVIEW_MODEL` or `REVIEW_MODEL_2` is used.

The workflow directory contains `app-build.yml`, `app-check.yml`, `langfuse-pr-closed.yml`, `openwiki.yml`, `skill-check.yml` and `toolkit-check.yml`. The only OpenWiki workflow is `openwiki.yml`. No `openwiki-update` workflow with its own limits exists, so the OpenWiki values on this page come from `openwiki.yml` alone.

## USD budgets

Budgets reach the Claude CLI as `--max-budget-usd`, which `scripts/lib/claude.mjs` adds only when the value is truthy. The scripts do not re-implement the CLI's cap. They sum the reported `total_cost_usd` values and, for eval, stop starting new cases once the sum reaches the limit.

| Limit | Default | Where set | Scope | Effect when reached |
| --- | --- | --- | --- | --- |
| `EVAL_BUDGET_USD` | `2` | `vars.EVAL_BUDGET_USD` (fallback `'2'`) in the skill-check eval step; fallback `2` in `run-eval.mjs` | The whole `run-eval.mjs` process, which evaluates one skill. The counter starts at zero for each process. | Checked before each case, so once the running total reaches the limit, the later cases are skipped: they are recorded as `skipped_budget`, the summary sets `budgetExceeded`, and the job keeps going. The running total includes candidate, reference and judge costs. |
| `EVAL_CASE_BUDGET_USD` | `0.5` | `vars.EVAL_CASE_BUDGET_USD` (fallback `'0.5'`) in the skill-check eval step; fallback `0.5` in `run-eval.mjs` | A single case: each candidate or reference agent run | Passed as `--max-budget-usd`. The run stops at the CLI cap, and its cost counts toward the `EVAL_BUDGET_USD` total. |
| Judge cap | `0.2` | constant in `run-eval.mjs`; not configurable | Each judge call | Passed as `--max-budget-usd`. A judge call that returns no structured verdict makes the case `error`. |
| `SECURITY_BUDGET_USD` | `0.3` | fallback in `security-review.mjs`; not set in workflows | Each skill reviewed | Passed as `--max-budget-usd`. A missing verdict becomes `error`, which blocks the gate. |
| `REVIEW_BUDGET_USD` | `0.5` | `vars.REVIEW_BUDGET_USD` (fallback `'0.5'`) in the workflow-level `env` of `app-check.yml`; fallback in `agent-review.mjs` | Each Claude `agent-review.mjs` call | Passed as `--max-budget-usd`. A missing verdict becomes `error`. The app-check workflow has no gate job, so the error is reported only in the PR comment. The Copilot reviewer does not use this value. |
| `REVIEW_COPILOT_MAX_CREDITS` | `1` | `vars.REVIEW_COPILOT_MAX_CREDITS` (fallback `'1'`) in the workflow-level `env` of `app-check.yml`; fallback in `lib/copilot-review.mjs` | Each Copilot review call | Passed to the Copilot CLI as `--max-ai-credits`; the script does not add its own spend check. A value that is not a positive number makes the call fail, and its verdict becomes `error`. Copilot runs report `costUsd` as null, so the spend is recorded as premium requests and AI credits instead. |

Three details matter when you change these numbers:

- **The eval total is per skill, not per PR.** The eval step runs `run-eval.mjs` once for each changed skill, and each process starts its own counter at zero. With `N` changed skills the worst-case total is about `N × EVAL_BUDGET_USD`.
- **The eval total can be overshot.** `EVAL_BUDGET_USD` is checked only before a case starts. A case that has started is never cut short. A case has two agent runs plus one judge call, so with default values one case can add roughly `2 × 0.5 + 0.2 = 1.2` USD after the check passes.
- **Plan review multiplies the review budget.** `agent-review.mjs --kind plan` makes one Claude call per changed `.plans/<ID>.md` file. The calls run one after another inside one `review` job, so each gets its own `REVIEW_BUDGET_USD`, and the 15-minute job limit can end the later ones.

`EVAL_BUDGET_USD`, `EVAL_CASE_BUDGET_USD`, `REVIEW_BUDGET_USD`, `REVIEW_COPILOT_MAX_CREDITS`, `REVIEW_MODEL` and `REVIEW_MODEL_2` are forwarded from repository variables. `SECURITY_BUDGET_USD`, `SECURITY_MODEL`, `EVAL_MODEL` and `EVAL_JUDGE_MODEL` can be set in the environment of a local run, but no workflow forwards them, so in CI they always take their script defaults.

No USD budget is set for OpenWiki. The workflow sets no budget variable, so its cost is bounded only by the model choice, the page concurrency and the job timeout.

## Call timeouts

`runClaude` in `scripts/lib/claude.mjs` takes a `timeoutMs` argument, defaulting to 300 000 ms (300 s). When the timer fires, it sends `SIGTERM` to the CLI process and does not escalate to `SIGKILL`. The process then closes without a `result` event. `ok` is false, `isError` is true and `subtype` is `no_result`, so every caller records the call as failed.

| Call | Timeout | Set in | Effect when reached |
| --- | --- | --- | --- |
| Eval candidate and reference runs | 300 s (default) | not passed by `run-eval.mjs`; `runClaude` default | Case status `error`. The judge is not called. |
| Eval judge | 120 s | `run-eval.mjs` | Case status `error`. |
| Security review | 180 s | `security-review.mjs` | Verdict `error`. The security step exits 1 and the gate fails. |
| Agent review, Claude reviewer | 600 s | `agent-review.mjs` passes `timeoutMs` to `runClaude` | Only `SIGTERM` is sent; no `result` event arrives, so the verdict is `error` and the report shows it. |
| Agent review, Copilot reviewer | 600 s | `agent-review.mjs` passes `timeoutMs` to `runCopilot` | `execFile` kills the process with `SIGKILL` and the subtype becomes a time-limit error; the verdict is `error`. |

## Job timeouts

GitHub's `timeout-minutes` ends a job that runs too long. The skill-check `eval` job has a 30-minute limit, the app-check `review` job 15 minutes and the app-check `report` job 24 minutes. Steps marked `if: always()` still run afterwards, so partial artifacts can reach the report job.

| Workflow | Job | Timeout (min) | Notes |
| --- | --- | --- | --- |
| `skill-check.yml` | `detect` | 5 | Checkout and changed-skill listing |
| | `lint` | 5 | Deterministic, no model |
| | `security` | 10 | One model call per changed skill, each capped at 180 s |
| | `eval` | 30 | Runs for any PR with changed skills, after `security` |
| | `report` | 5 | Builds comment, sends metrics |
| | `gate` | 2 | Decides the required `gate` check |
| `app-check.yml` | `detect` | 5 | Path filters for `app/` and `.plans/` |
| | `review` | 15 | Matrix of kind (`plan` when a `.plans/<ID>.md` file changed, `impl` when `app/` changed) × reviewer (`claude`, `openai`); matrix entries run in parallel, and each reviewer call is capped at 600 s |
| | `report` | 24 | Comment and metrics, plus up to about 21 minutes waiting for the `app-build` result |
| `app-build.yml` | `build` | 20 | Linux only; runs `app/setup.sh all` and `app/check.sh all`; no secrets |
| `openwiki.yml` | `changes` | 5 | Decides whether to generate and whether to publish |
| | `generate` | 60 | Full generation, commit and PR on `main`, preview export elsewhere |
| | `pages` | 10 | Pages export and deployment |

The `app-build` workflow runs on pull requests that change `app/**`. Its result is not a gate of app-check. Instead, the app-check `report` job polls the `app-build` run for the PR head SHA up to 125 times, 10 seconds apart (about 21 minutes), and records `unavailable` if no conclusion appears. The 24-minute `report` limit covers that wait.

Other concurrency controls also limit cost:

- `skill-check` and `app-check` each use their own per-PR concurrency group (`skill-check-<PR number>` and `app-check-<PR number>`) with `cancel-in-progress: true`, so a new push cancels the previous run of that workflow, including its paid security, eval or review steps.
- `skill-check` is triggered only by `opened`, `synchronize` and `reopened`. Adding a label does not re-run it. `app-check` also listens to `labeled` and `unlabeled`, so a label change re-runs its reviews, which read the labels of that event.
- `openwiki.yml` queues generation in the group `openwiki-generate-<ref>` and page publication in `openwiki-pages`, both with `cancel-in-progress: false`. A cancelled generation would lose all its work. A waiting run that is replaced loses no changes, because the next run takes the current `main`.

## OpenWiki page concurrency and triggers

`openwiki.yml` sets `OPENWIKI_PAGE_CONCURRENCY` to `"8"`, which is the largest value the bundled OpenWiki library accepts. The library reads the variable in `resolvePageConcurrency`: unset means 1, and any value that is not an integer from 1 to 8 makes the run fail with an "Invalid OPENWIKI_PAGE_CONCURRENCY" error. The setting controls how many model calls run at once, so it is the main cost and rate-limit lever for a generation run.

Which events start a paid run:

- A push to `main` starts the `generate` job when the `changes` job finds any changed path outside `openwiki/`, or the path `openwiki/INSTRUCTIONS.md`. A push that touches only other `openwiki/` files skips generation and only publishes the Pages site.
- `workflow_dispatch` always generates. Runs outside `main` produce only a preview artifact, because the commit step runs only on `main`.
- The mode is `init` when the `mode` input is `init` or `openwiki/index.md` is missing. Otherwise it is `update`. `init` rebuilds the whole wiki, so it has the largest model spend.

## Size and count thresholds

| Limit | Value | Where set | Enforced by | Effect when exceeded |
| --- | --- | --- | --- | --- |
| `SKILL.md` line count | 500 lines | `MAX_LINES` in `scripts/lint-skill.mjs` | lint | `block` verdict. The lint result blocks the gate. |
| `description` length | 1024 characters | `MAX_DESCRIPTION` in `lint-skill.mjs` | lint | `block`. |
| `description` minimum | 40 characters | constant in `lint-skill.mjs` | lint | `warn` only. |
| Eval cases per skill | 2 to 3 | `lint-skill.mjs` | lint | `block` for fewer or more. |
| Skill file size | 200 000 bytes | constant in `lint-skill.mjs` | lint | `warn` only. The oversized file is skipped by the risky-pattern scan and URL-host check, so a warning does not mean the file was inspected. |
| Review diff | 150 000 characters | `MAX_DIFF_CHARS` in `agent-review.mjs` | implementation review only | Diff is cut and `... (diff obcięty)` is appended. The prompt tells the reviewer to review the visible part. The plan review has no cut. |
| Review findings | 15 | `maxItems` in `schemas/review-verdict.json`, plus the instruction in `prompts/agent-review-ci.md` | the schema and the prompt (Claude reviewer); `normalizeVerdict` in `scripts/lib/copilot-review.mjs` (Copilot reviewer) | Claude: `agent-review.mjs` does not slice `findings`, so the cap relies on the structured-output schema. Copilot: findings beyond `maxItems` are dropped in code. |
| OpenWiki page concurrency | 8 (max) | `OPENWIKI_PAGE_CONCURRENCY: "8"` in `openwiki.yml` | OpenWiki library, which accepts integers 1 to 8 | Concurrent model calls per run. An out-of-range value makes OpenWiki fail. |

The findings limit lives in three places. The schema constrains the structured output and also drives the Copilot slice, the prompt asks for it, and the Claude path stores whatever the structured output contains. Changing the number therefore means editing the schema and the prompt, and checking the Copilot reviewer's behaviour in `copilot-review.mjs`.

## How the pieces connect

```mermaid
flowchart TD
  A[PR opened, synchronized or reopened] --> B[detect: changed skills]
  B --> C[lint: deterministic, no budget]
  C --> D[security: 0.3 USD and 180 s per skill]
  D --> G[gate: fails when lint or security is not success]
  B --> E[eval: no label gate, 2 USD total per skill]
  D -. eval waits for security; model step runs only on success .-> E
  E --> R[report: comment and metrics]
  G --> R
```

## Failure semantics

- **A missing verdict is an error, not a pass.** `security-review.mjs` uses `verdict ?? "error"` and exits with 1 for `block` or `error`. The skill-check gate then fails, so a budget or timeout hit on the security step blocks the PR instead of letting it through.
- **Eval failures do not block.** The eval step ends with `|| echo "::warning::..."`, and the gate job does not depend on eval. The eval job runs even when `security` failed, but its model step runs only when `security` succeeded. A budget-skipped or errored case lowers the reported score but never fails the PR.
- **Lint is free but can block.** The lint job calls no model, so it costs nothing. Its size and contract thresholds (500 lines, 1024 characters, 2 to 3 cases) do block the gate.
- **A failed OpenWiki generation changes nothing published.** The commit step (which pushes the `openwiki/update` branch and opens or updates its PR) and the preview-export step have `if:` expressions that test only the ref. Without a status function in the expression, GitHub still requires `success()`, so they run only after a successful generation. No workflow in the tree sets `continue-on-error`. A generation that fails or hits the 60-minute timeout therefore leaves any open documentation PR, `main` and the Pages site unchanged.

## Where to change a limit

- For a value that operators should tune per repository, set a repository variable. Today that is `EVAL_BUDGET_USD`, `EVAL_CASE_BUDGET_USD`, `REVIEW_BUDGET_USD`, `REVIEW_COPILOT_MAX_CREDITS`, `REVIEW_MODEL`, `REVIEW_MODEL_2`, `OPENWIKI_MODEL_ID` and `LANGFUSE_HOST`.
- For everything else, change the constant in the script or the `timeout-minutes` field in the workflow. Update this page and the pipeline pages when you do.
- `SECURITY_BUDGET_USD`, `SECURITY_MODEL`, `EVAL_MODEL` and `EVAL_JUDGE_MODEL` are read from the environment by the scripts, but the workflows do not pass them. Wiring them up is a workflow change and needs a review of its effect on the security gate.

For the agent invocation model behind these budgets, see [Eval harness](../architecture/eval-harness.md). For how traces and metrics that record these costs reach Langfuse, see [Langfuse tracing](../integrations/langfuse-tracing.md).
