---
type: "Reference"
title: "GitHub Actions Workflows and PR Comments"
description: "Map of the six GitHub Actions workflows: triggers, branch and path filters, trusted base versus PR head checkouts, per-job token scopes, artifacts, the skill-check gate, the app-check labeled and unlabeled re-review with model labels, marker-based PR comment upserts, and the base-branch Langfuse PR-closed scoring."
tags: [github-actions, ci, pull-requests, artifacts, pr-comments, permissions, skill-check, app-check, app-build, labels]
openwiki_generated: true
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
  - id: openwiki-source-6d3ac2bdfb0e76882a670989
    resource: repo://.github/workflows/openwiki.yml
  - id: openwiki-source-b27de6cbc17c225c5a526564
    resource: repo://.github/workflows/skill-check.yml
  - id: openwiki-source-d001a6b6f0e8977a90a49745
    resource: repo://.github/workflows/toolkit-check.yml
  - id: openwiki-source-f317ee207e1653d2033c81a4
    resource: repo://CONTRIBUTING.md
  - id: openwiki-source-dc1e0c2496af73906d0b3e46
    resource: repo://scripts/agent-review.mjs
  - id: openwiki-source-42e6e72db2edf0e7ba9927f2
    resource: repo://scripts/app-report.mjs
  - id: openwiki-source-ba7e5d3d8f71732d28f83746
    resource: repo://scripts/changed-skills.mjs
  - id: openwiki-source-b9621c54d293f70ed05d9866
    resource: repo://scripts/eval-preflight.mjs
  - id: openwiki-source-6577694b83871957502f3e7b
    resource: repo://scripts/lib/copilot-review.mjs
  - id: openwiki-source-c3b4d9045a6078d749d50c0d
    resource: repo://scripts/lib/github.mjs
  - id: openwiki-source-ed564a477d304253ef0915e4
    resource: repo://scripts/lib/review-models.mjs
  - id: openwiki-source-0cb0d19b03b774eb62ef10f7
    resource: repo://scripts/report.mjs
  - id: openwiki-source-b0e34df01d3fb0a99df0ea6e
    resource: repo://scripts/security-review.mjs
  - id: openwiki-source-4ed0041efde0dbb9c8e4d560
    resource: repo://scripts/to-langfuse.mjs
generated: { by: "openwiki/0.9.0", at: "2026-12-10T11:41:11.571Z" }
---

# GitHub Actions Workflows and PR Comments

This page maps the six GitHub Actions workflows in `.github/workflows/` and explains how their jobs pass data to each other and publish results. The two PR-check workflows are [`skill-check.yml`](../../.github/workflows/skill-check.yml) and [`app-check.yml`](../../.github/workflows/app-check.yml). The application build runs in its own workflow, [`app-build.yml`](../../.github/workflows/app-build.yml). The comment writers are [`scripts/report.mjs`](../../scripts/report.mjs) and [`scripts/app-report.mjs`](../../scripts/app-report.mjs), and they use the REST helper in [`scripts/lib/github.mjs`](../../scripts/lib/github.mjs). Fixtures, demo code, `node_modules/`, and tests are out of scope.

The main rule is that scripts, prompts, skill definitions, and schemas always come from the base commit (`trusted/`). PR content (`pr/`) is read as data. The one exception is the app build, which runs PR code in a job that has no secrets. For the threat model, see [Trust boundaries](../concepts/trust-boundaries.md).

## Workflow map

The table lists every workflow under `.github/workflows/`. Branch filters use `main`, `workshop-a`, and `workshop-b` for the PR workflows that declare them. Permissions are the workflow-level block first, then the job scopes.

| Workflow | Trigger and types | Branch filter | Paths | Permissions | Jobs and purpose |
|---|---|---|---|---|---|
| `skill-check.yml` | `pull_request_target`, types `opened`, `synchronize`, `reopened`. No `labeled` trigger | `main`, `workshop-a`, `workshop-b` | `**`, `!openwiki/**`, `openwiki/INSTRUCTIONS.md` | Workflow `{}`. `detect`, `lint`, `security`, `eval`: `contents: read`. `report`: plus `pull-requests: write`, `issues: write`. `gate`: `{}` | `detect`, `lint`, `security`, `eval`, `report`, `gate`. Lint and model-based security review of changed skills, eval, one upserted PR comment, and the required gate |
| `app-check.yml` | `pull_request_target`, types `opened`, `synchronize`, `reopened`, `labeled`, `unlabeled` | `main`, `workshop-a`, `workshop-b` | `app/**`, `.plans/**` | Workflow `{}`. `detect`, `review`: `contents: read`. `report`: `contents: read`, `actions: read`, `pull-requests: write`, `issues: write` | `detect`, `review` (matrix of kind and reviewer), `report`. Agent reviews of plans and implementation, read of the `app-build` conclusion, one upserted PR comment. No gate |
| `app-build.yml` | `pull_request`, types `opened`, `synchronize`, `reopened` | `main`, `workshop-a`, `workshop-b` | `app/**` | Workflow `{}`. `build`: `contents: read` | `build`. Runs `app/setup.sh all` and `app/check.sh all` from the PR head with no secrets. No artifact and no comment |
| `langfuse-pr-closed.yml` | `pull_request_target`, type `closed` | `main`, `workshop-a`, `workshop-b` | Same as `skill-check.yml` | Workflow `{}`. `score`: `contents: read`, `actions: read` | `score`. Runs base-branch `to-langfuse.mjs --pr-closed` and adds a `merged` score to existing Langfuse traces |
| `toolkit-check.yml` | `pull_request`, default types `opened`, `synchronize`, `reopened` | `main` only | `.github/workflows/**`, `scripts/**`, `test/**`, `package*.json` | Workflow `contents: read`. `test`: inherits `contents: read` | `test`. Runs `npm ci`, `npm run lint`, and `npm test`. No secrets and no comment |
| `openwiki.yml` | `push` to `main`; `workflow_dispatch` with `mode` (`update` or `init`) | `main` | None (a `changes` job diffs the push) | Workflow `{}`. `changes`: `contents: read`. `generate`: `contents: write`, `pull-requests: write`. `pages`: `contents: read`, `pages: write`, `id-token: write` | `changes`, `generate`, `pages`. Regenerates the wiki and opens or updates the `openwiki/update` PR, and publishes Pages from `main`. Not a PR-check workflow; no PR comment |

`pull_request_target` runs the workflow definition from the base repository, with base-repository secrets available to its jobs. A PR head is checked out only in jobs that opt in, as described in the next section.

## Checkouts: trusted base and PR head

Every job that runs repository scripts checks out the base commit into `trusted/`. Jobs that read PR content also check out the head into `pr/`. The PR-head checkouts in the two `pull_request_target` workflows set `allow-unsafe-pr-checkout: true`. Every checkout in these workflows sets `persist-credentials: false`, so the job token is not left in the git configuration.

- `skill-check` `detect` checks out the head (`fetch-depth: 0`) and the base. It runs `trusted/scripts/changed-skills.mjs --repo pr` to diff `BASE_SHA...HEAD_SHA`.
- `skill-check` `lint`, `security`, and `eval` check out both trees and run the base scripts against `pr/<skill>`. `eval` takes its fixtures from `trusted/fixtures` and uses the base copy of a skill as the baseline when `trusted/<skill>/SKILL.md` exists.
- `skill-check` `report` checks out only `trusted/`. `gate` checks out nothing.
- `app-check` `detect` checks out only the head and derives the `app` flag and the `kinds` list from `git -C pr diff --name-only`.
- `app-check` `review` (one job per kind and reviewer) checks out both trees. `agent-review.mjs` resolves its skill text and prompts from its own `ROOT`, which is the base checkout, so a PR cannot replace the reviewer's instructions. The PR is copied into a workspace by a filter that drops `.git`, `node_modules`, `.claude`, `.github`, `.copilot`, `.mcp.json`, `.env` and `.env.*` names, and symbolic links, so the agent reads a copy with those files removed.
- `app-check` `report` checks out only `trusted/`.
- `app-build` `build` checks out only `HEAD_SHA` and runs `bash app/setup.sh all` and `bash app/check.sh all` from the PR tree. Because the trigger is `pull_request`, a fork PR gets no repository secrets and a read-only token.
- `langfuse-pr-closed` `score` checks out only the base commit (`github.event.pull_request.base.sha`) into `trusted/` and runs `trusted/scripts/to-langfuse.mjs`. It never checks out the PR head, so the scoring code for a closed PR is the version on the base branch.

## Pinned actions and tool versions

All `uses:` references are pinned to full commit SHAs, with the release in a trailing comment. The workflows use `actions/checkout` v7.0.1, `actions/setup-node` v7.2.0, `actions/setup-dotnet` v6.1.0, `actions/upload-artifact` v7.0.2, `actions/download-artifact` v8.0.2, `actions/upload-pages-artifact` v5.0.0, and `actions/deploy-pages` v5.0.1. The model-calling jobs install the Claude Code CLI at the version in `CLAUDE_CODE_VERSION` (`2.1.340`). The app-check `review` job for the `openai` reviewer also installs `@github/copilot` at `1.0.124`. Changing an action means changing its SHA in the workflow file, which is covered by the `.github/` ownership rule in [Repository Layout and Area Owners](../architecture/repository-overview.md).

## Permissions and secrets per job

Both PR-check workflows set `permissions: {}` at the workflow level. Each job then grants only what it needs:

| Workflow and job | Token scopes | Secrets in scope |
|---|---|---|
| `skill-check` `detect`, `lint` | `contents: read` | None |
| `skill-check` `security`, `eval` | `contents: read` | `ANTHROPIC_API_KEY`, in the model step only |
| `skill-check` `report` | `contents: read`, `pull-requests: write`, `issues: write` | `LANGFUSE_*`, in the Langfuse step only |
| `skill-check` `gate` | `{}` | None |
| `app-check` `detect` | `contents: read` | None |
| `app-check` `review`, `claude` entries | `contents: read` | `ANTHROPIC_API_KEY`, in the review step only |
| `app-check` `review`, `openai` entries | `contents: read` | `COPILOT_GITHUB_TOKEN`, in the review step only |
| `app-check` `report` | `contents: read`, `actions: read`, `pull-requests: write`, `issues: write` | `LANGFUSE_*`, in the Langfuse step only |
| `app-build` `build` | `contents: read` | None |
| `toolkit-check` `test` | `contents: read` | None |
| `langfuse-pr-closed` `score` | `contents: read`, `actions: read` | `LANGFUSE_*` and `GITHUB_TOKEN` in the step environment |
| `openwiki` `generate` | `contents: write`, `pull-requests: write` | `ANTHROPIC_API_KEY` and `LANGFUSE_*` in the generate step |
| `openwiki` `pages` | `contents: read`, `pages: write`, `id-token: write` | None |

Write access to pull requests and issues exists only in the two PR-check report jobs, and in `openwiki` `generate` for its own `openwiki/update` PR. The PR-check report jobs never run model code: they consume JSON artifacts, post a comment with `GITHUB_TOKEN` passed through the environment, and send metrics to Langfuse.

The model-calling jobs have no same-repository condition. The only repository-identity check in these workflows is the `openwiki/update` skip described below. Because the PR-check workflows use `pull_request_target`, which runs in the base repository context, repository secrets are available to their jobs even when the PR head is a fork. Whether a fork PR may reach `ANTHROPIC_API_KEY` or `COPILOT_GITHUB_TOKEN` is therefore decided by the trigger and the step-level `env`, not by an explicit guard. If the policy is that fork PRs must not reach model calls, an explicit `same_repo` condition has to be added to those jobs.

## Artifacts between jobs

Jobs pass results to the report job through `actions/upload-artifact`. Each artifact has a fixed name and retention. The upload steps use `if-no-files-found: ignore`, so a missing file produces no artifact rather than a failed upload.

| Workflow | Artifact | Produced by | File uploaded | Retention | Upload condition |
|---|---|---|---|---|---|
| `skill-check` | `lint` | `lint` | `out/lint.json` | 7 days | `if: always()` |
| `skill-check` | `security` | `security` | `out/security.json` | 7 days | `if: always()` |
| `skill-check` | `eval` | `eval` | `out/evals/` (one JSON per skill; `eval-errors.txt` when preflight rejects a skill) | 7 days | `if: always()` |
| `skill-check` | `metrics` | `report` | `metrics.json` | 30 days | None |
| `app-check` | `<kind>-<reviewer>-review` (`plan-claude-review`, `plan-openai-review`, `impl-claude-review`, `impl-openai-review`) | `review` | `out/<kind>-<reviewer>.json` | 7 days | `if: always()` |
| `app-check` | `metrics` | `report` | `metrics.json` | 30 days | None |

`app-build` produces no artifact. Its result reaches `app-check` through the Actions API (see below). The `metrics` artifact is written by the report job itself and is not downloaded back; its file is read directly by the Langfuse step.

The layouts differ between the two report jobs:

- `skill-check` `report` downloads each artifact by name, into `out/lint`, `out/security`, and `out/eval`. Each download is conditional on the producing job's `artifact` output being non-empty. `report.mjs` reads `out/lint/lint.json`, `out/security/security.json`, the per-skill JSON files in `out/eval/`, and `out/eval/eval-errors.txt`.
- `app-check` `report` downloads with `pattern: "*-review"` and `merge-multiple: true` into `out/`. The files therefore land directly in `out/` as `plan-claude.json`, `plan-openai.json`, `impl-claude.json`, and `impl-openai.json`, and `app-report.mjs` reads them with `--reviews out`. It looks up `<kind>-<reviewer>.json` for each kind and for the `claude` and `openai` reviewers.

```mermaid
flowchart TD
  D["detect: changed skills and count"] --> L["lint: uploads lint"]
  L --> S["security: uploads security"]
  D --> E["eval: uploads eval"]
  S --> E
  L --> R["report: download-artifact into out"]
  S --> R
  E --> R
  R --> C["report.mjs: upsert PR comment"]
  R --> M["metrics.json: uploaded 30 days"]
  M --> LF["to-langfuse.mjs"]
  L --> G["gate: reads needs results"]
  S --> G
```

Caption: the `skill-check` job graph. Artifacts flow from `lint`, `security`, and `eval` into `report`. `gate` decides from job results, not from the comment, and `eval` is not in its `needs`.

```mermaid
flowchart TD
  D["detect: app flag and kinds"] --> RV["review: kind x reviewer matrix"]
  RV --> A["upload kind-reviewer-review artifacts"]
  A --> R["report: download merge-multiple into out"]
  D --> B["Read build result: poll app-build when app is true"]
  B --> R
  R --> C["app-report.mjs: upsert app-check-report comment"]
  R --> M["metrics.json: uploaded 30 days"]
  M --> LF["to-langfuse.mjs"]
```

Caption: the `app-check` job graph. The `review` matrix produces one artifact per kind and reviewer. `report` polls the `app-build` conclusion only when `app/` changed, and no job depends on the verdicts.

## Skip rule for `openwiki/update`

`detect` in both PR-check workflows, `gate` in `skill-check`, and the `score` job in `langfuse-pr-closed` all carry the same condition:

```yaml
if: github.event.pull_request.head.repo.full_name != github.repository || github.head_ref != 'openwiki/update'
```

A same-repository PR whose head branch is `openwiki/update` therefore skips these jobs, and the jobs that depend on `detect` are skipped with them. A fork PR from a branch with that name still runs. The `openwiki` workflow's `generate` job writes that branch and its PR (see [Other workflows](#other-workflows)).

## Gate and report conditions

Two decisions depend on job results rather than on comment text.

`gate` (skill-check) runs with `if: always()` and the skip rule above. It needs `detect`, `lint`, and `security`, and it reads only their results. It exits in this order:

1. If `detect` did not succeed, it fails with `Nie udało się ustalić zmienionych skilli`.
2. If `count` is `0`, it passes with `PR nie zmienia skilli – przepuszczam.`
3. If `lint` did not succeed, it fails.
4. If `security` did not succeed, it fails.

Otherwise it passes. `eval` is not in `needs`, so eval results never affect the gate. There is no fork-specific branch in `gate`: a fork PR that changes skills is judged on lint and security like any other PR.

The `report` job of `skill-check` runs with `if: always() && detect succeeded && count != 0`. It has no same-repository condition, so it also runs for fork PRs. The `lint`, `security`, and `eval` jobs use the same `count != 0` guard. A PR without skill changes therefore gets a passing `gate`, no model calls, and no comment.

`report` of `app-check` runs with `if: always() && detect succeeded && kinds != '[]'`. It has no gate, so its review verdicts are advisory and never change the workflow result. The `Read build result` step runs only when `detect` set `app` to `true`. It polls `repos/$GITHUB_REPOSITORY/actions/workflows/app-build.yml/runs?event=pull_request&head_sha=$HEAD_SHA` up to 125 times with a 10-second pause (about 21 minutes). It keeps the first run whose `head_repository.id` matches the PR head repository, whose `display_title` is `app-build PR #<number>`, and whose conclusion is a final value (`success`, `failure`, `cancelled`, `skipped`, `timed_out`, `action_required`, `neutral`, or `stale`). If no run qualifies, the comment shows `unavailable`. When `app` is `false`, the step is skipped and `BUILD_RESULT` falls back to `skipped`.

The report script does not own the gate decision. If `lint.json` is missing, `report.mjs` renders the lint verdict as `pass` (`l?.verdict ?? "pass"`), but `gate` still fails because `needs.lint.result` is not `success`. The comment is for people; `gate` is the job result.

## Labels and the app-check re-review

`app-check` is the only PR-check workflow that listens for labels. Its trigger list includes `labeled` and `unlabeled` next to `opened`, `synchronize`, and `reopened`. The paths filter still applies, so a label change starts a run only on a PR that touches `app/**` or `.plans/**`. `skill-check` and `langfuse-pr-closed` do not listen for labels, and no workflow reads or removes the `run-eval` label.

The labels reach the review jobs through `REVIEW_LABELS`, which the workflow sets from `github.event.pull_request.labels.*.name`. For each reviewer, `reviewModel()` in [`review-models.mjs`](../../scripts/lib/review-models.mjs) maps the known labels to models:

| Reviewer | Configured model (variable, script fallback) | Labels and the model they select |
|---|---|---|
| Claude | `REVIEW_MODEL`, fallback `claude-sonnet-5-5` | `model:haiku` → `claude-haiku-5-5`; `model:sonnet` → `claude-sonnet-5-5`; `model:opus` → `claude-opus-5-5` |
| Copilot (`openai`) | `REVIEW_MODEL_2`, fallback `gpt-5.3-codex` | `model:gpt-5.3-codex` → `gpt-5.3-codex`; `model:gpt-5.4` → `gpt-5.4` |

The rule is the same for both reviewers. If exactly one distinct model is selected by the labels the reviewer knows, that model is used. If no label or several different models are selected, the configured model is used. Labels that belong to the other reviewer are ignored, and unknown labels have no effect. The labels select only the model: they do not change which kinds are reviewed, and they do not affect the report's build check or any gate.

Each label change re-runs the review and report jobs for that PR. The new run cancels an in-flight app-check run for the same PR (see [Concurrency](#concurrency)), and the report replaces the same `app-check-report` comment.

## Upserting one PR comment

Each report script keeps one comment per PR and updates it on later runs. The shared helpers are in [`scripts/lib/github.mjs`](../../scripts/lib/github.mjs):

- `github(path, init)` calls `https://api.github.com/repos/${GITHUB_REPOSITORY}${path}` with `Authorization: Bearer ${GITHUB_TOKEN}`, the `application/vnd.github+json` accept header, and `x-github-api-version: 2022-11-28`. It throws on any non-OK response.
- `findComment(pr, marker)` lists the PR's issue comments in pages of 100, for at most 10 pages. It returns the first comment whose `user.type` is `Bot` and whose body contains the marker. A marker pasted by a human cannot take over the report.
- `upsertComment(pr, marker, body)` sends a `PATCH` to `issues/comments/{id}` when a matching comment exists, and a `POST` to `issues/{pr}/comments` otherwise.

```mermaid
sequenceDiagram
  participant R as report.mjs
  participant G as GitHub REST API
  R->>G: GET issue comments, pages 1 to 10
  G-->>R: comment list
  alt Bot comment with marker found
    R->>G: PATCH issues comments by id
  else Not found
    R->>G: POST issue comments
  end
```

Caption: the upsert in `upsertComment`. The lookup is by marker and author type, not by stored comment id.

Markers and their owners:

- `<!-- skill-check-report -->` is written by `report.mjs` for skill-check.
- `<!-- app-check-report -->` is written by `app-report.mjs` for app-check.
- `<!-- skill-check-eval-start -->` and `<!-- skill-check-eval-end -->` delimit the eval section inside the skill-check comment. `app-report.mjs` has no eval section.

The eval section is built only from the eval JSON files of the current run. When there are none, `report.mjs` shows one of three messages instead:

- if `eval-errors.txt` lists rejected skills, a block titled `Eval zablokowany przed wywołaniem modelu` with the reasons;
- if `EVAL_RESULT` is `failure`, `Eval zakończył się błędem. Szczegóły w przebiegu CI.`;
- if a skill is blocked by lint or security, `Eval pominięty: lint lub kontrola bezpieczeństwa nie przeszły.`

Each post replaces the whole comment body. `report.mjs` has no carry-over of an eval section from an earlier commit.

Two limits follow from the lookup. Only the first 1,000 comments on the PR are searched, so on a very long PR the script posts a new comment instead of updating the old one. A run with `--comment` and without `--post` does not read or update the PR comment. The workflows always pass `--post` and separately append `comment.md` to `$GITHUB_STEP_SUMMARY`.

The report scripts accept no fork-specific option. The options of `report.mjs` are `--lint`, `--security`, `--eval-dir`, `--eval-errors`, `--metrics`, `--comment`, and `--post`. `app-report.mjs` takes `--build`, `--reviews`, `--metrics`, `--comment`, and `--post`. Because the report jobs run for fork PRs as well, a fork PR gets the same kind of comment as a same-repository PR.

## Untrusted text: `safe()` and `redact()`

Lint messages, security summaries and reasons, quotes from skill files, eval case ids, and agent review summaries and findings all come from text the PR controls or from a model that read the PR. Before any of it reaches a comment, the report scripts pass it through `safe()` from [`scripts/lib/github.mjs`](../../scripts/lib/github.mjs). The function does four things, in order:

1. `redact()` masks Anthropic and Langfuse secret key patterns (`sk-ant-…`, `sk-lf-…`) and the literal values of `ANTHROPIC_API_KEY`, `LANGFUSE_SECRET_KEY`, and `GITHUB_TOKEN` when they are at least eight characters long.
2. Each `@` gets a zero-width space after it, so the text cannot mention users or teams.
3. `<` becomes `&lt;`, so the text cannot open HTML markup.
4. Newlines become spaces, so one finding stays on one list line.

`report.mjs` applies `safe()` to lint messages and locations, security summaries, reasons, and quotes (the quote is truncated to 200 characters after `safe()`), eval case ids, and eval-error reasons. `app-report.mjs` applies it to the review target, the ticket, the summary, and each finding's location and issue. Reviewer and security text is never trusted as formatting.

Skill names are interpolated without `safe()`. They appear in backticks in the table, which is safe because `changed-skills.mjs` accepts only paths matching `plugins/<plugin>/skills/<name>` with lowercase letters, digits, and hyphens, and exits with an error for any other name. Numbers and model names are formatted by the scripts themselves.

`redact()` is called only from `safe()`, so it protects comments and the step summary, which is where report text is published. The raw JSON artifacts are not redacted; they are readable only by people and jobs that can download artifacts from the run.

## Eval in skill-check

Eval is not label-gated. `skill-check.yml` triggers on `opened`, `synchronize`, and `reopened` only, and no workflow reads or removes a `run-eval` label. `detect` outputs only `skills` and `count`. The `eval` job runs whenever `detect` succeeded and at least one skill changed, which matches the description in [CONTRIBUTING.md](../../CONTRIBUTING.md): no label and no approval step is needed.

The `eval` job works as follows:

1. `eval-preflight.mjs` runs first, in a step with no API key. It rejects any skill whose directory contains links, hidden paths, executable or non-Markdown/YAML files, dynamic command syntax, or frontmatter fields other than `name`, `description`, and `allowed-tools`. Rejections are written as a JSON list to `out/evals/eval-errors.txt`, and the job fails.
2. For each changed skill, `run-eval.mjs` compares the PR skill with the base copy when `trusted/<skill>/SKILL.md` exists. Otherwise it runs without a skill. A failure in one skill prints a `::warning::` and the loop continues.
3. The eval step runs only when `security` succeeded (`needs.security.result == 'success'`). Its budgets come from `EVAL_BUDGET_USD` (default `2`) and `EVAL_CASE_BUDGET_USD` (default `0.5`), both overridable as repository variables.

Eval results never affect `gate`.

## Concurrency

`skill-check` and `app-check` use the groups `skill-check-<PR number>` and `app-check-<PR number>`, and `app-build` uses `app-build-<PR number>`. All three set `cancel-in-progress: true`, so a newer run for the same PR cancels the one in progress. This includes the label-driven `labeled` and `unlabeled` runs of `app-check`. Each report finds and updates the comment on its own, by marker, so the newest result replaces the older one in the same comment. The `openwiki` `generate` job is the exception: it uses a per-ref group with `cancel-in-progress: false`.

## Other workflows

- **`toolkit-check.yml`** runs `npm ci --ignore-scripts`, then `npm run lint` and `npm test`, on PRs to `main` that change workflows, scripts, tests, or package manifests. It uses `contents: read`, has no secrets, and posts no comment.
- **`langfuse-pr-closed.yml`** runs when a PR to `main`, `workshop-a`, or `workshop-b` is closed, except for same-repository PRs from `openwiki/update`. It is the base-branch variant of the PR workflows: it checks out `github.event.pull_request.base.sha` into `trusted/` and runs `node trusted/scripts/to-langfuse.mjs --pr-closed` with the PR number, the head branch name, and the merged flag. It does not check out the PR head. The script lists the `skill-check` and `app-check` runs whose title is `<workflow> PR #<number>` on the PR's head branch, recomputes the trace id for each run attempt, and posts a `merged` score of `1` or `0` to each trace. A Langfuse error only prints a warning.
- **`openwiki.yml`** runs on pushes to `main`. A `changes` job decides whether to regenerate (any change outside `openwiki/**`, or a change to `openwiki/INSTRUCTIONS.md`) and whether to publish (a change under `openwiki/**` only). The `generate` job commits to the `openwiki/update` branch and opens or updates its PR into `main`. It closes that PR when the regenerated wiki has no content change. Pages publishes from `main` only, never from a PR. See [OpenWiki generation](../operations/openwiki-generation.md).

## Operations and failure modes

- `GITHUB_REPOSITORY`, `GITHUB_TOKEN`, and `PR_NUMBER` must be set for the report scripts to post. `PR_NUMBER` comes from `github.event.pull_request.number`. Without it, `pr` is `null` and the comment API path is invalid.
- `HEAD_SHA` is set at workflow level in `skill-check`, `app-check`, and `app-build`. It is used for the commit label in the comments and for the build-run lookup.
- Changing the marker strings (`skill-check-report`, `app-check-report`, `skill-check-eval-start/end`) orphans existing comments. The next run posts a new comment, and the old one stays on the PR.
- If `app-build` has no final conclusion for the head SHA after about 21 minutes, the `app-check` comment shows that the result is unavailable. The `app-check` report still posts, and the review verdicts are still shown.
- A missing lint result is shown as `pass` in the comment, while `gate` fails. Read the job result, not the comment, for merge decisions.
- If `eval-preflight.mjs` rejects a skill, the `eval` job fails, the comment explains why, and `gate` is unaffected.
- An app-check review whose reviewer has no token (`COPILOT_GITHUB_TOKEN` for the `openai` reviewer) produces a `skipped` result rather than a failure, and the report shows it as skipped.
- A label change on a PR that touches neither `app/**` nor `.plans/**` starts no app-check run, so its model label has no effect until a path in that filter changes.
- A Langfuse error never fails a job. `to-langfuse.mjs` exits successfully without keys and prints `::warning::` on send errors.
- Fork PRs reach the model-calling steps (see [Permissions and secrets per job](#permissions-and-secrets-per-job)). Keep that in mind when changing trigger types or adding same-repository conditions.
- The focused CI tests in `test/ci-scripts.test.mjs` cover the label-to-model mapping in `reviewModel`, the pairing and skipped-build rendering in `app-report`, the skipped Copilot reviewer, the PR-copy filter in `agent-review`, and the no-key and OTLP shapes of `to-langfuse`. `test/lint.test.mjs` covers the rejection of unsafe skill names in `changed-skills` and the `report` metrics shape.

## Extension points

- To add a comment section, add a marker, render untrusted text through `safe()`, and go through `upsertComment` so it updates instead of duplicating.
- To add an artifact in skill-check, give it a name in the producing job with `if: always()` where partial output is useful, then download it in `report` under `out/<name>/`. In app-check, the `*-review` pattern and `merge-multiple` determine where files land, so a new reviewer needs a file named `<kind>-<reviewer>.json` and a matching entry in `REVIEWERS` in `app-report.mjs`.
- To add a model label for app-check, add it to the reviewer's label map in `review-models.mjs`. The label reaches the review jobs through `REVIEW_LABELS` without any workflow change.
- To call the PR API, use `github(path, init)`. It already applies the token, the API version, and the repository base URL.
- Any new script that reads PR text must treat it as data and pass it through `safe()` before writing it to a comment.
- To add model-calling jobs, decide explicitly whether fork PRs may reach the API key, and add a `same_repo` condition if they may not.

## Related pages

- [Trust boundaries](../concepts/trust-boundaries.md) describes the trusted base and untrusted head model.
- [Skill check pipeline](../operations/skill-check-pipeline.md) and [App check pipeline](../operations/app-check-pipeline.md) describe the jobs of each workflow in more depth.
- [Review agent runtime](../architecture/review-agent-runtime.md) describes how `agent-review.mjs` runs and selects reviewer models.
- [Langfuse tracing](langfuse-tracing.md) describes the traces that `to-langfuse.mjs` writes and the `merged` score.
- [Verdicts, Severity Levels, and Metrics](../concepts/verdicts-and-metrics.md) defines the verdict values and the `metrics.json` schema.
- [Cost and Limits](../operations/cost-and-limits.md) describes the budget variables.
- [Repository Layout and Area Owners](../architecture/repository-overview.md) lists the ownership rules for `.github/` and `scripts/`.
