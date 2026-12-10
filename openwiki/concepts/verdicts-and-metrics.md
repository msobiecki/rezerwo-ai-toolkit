---
type: concept
title: Verdicts, findings and metrics
description: Reference for the verdict, severity and gate vocabulary produced by skill-check and app-check (lint, security, eval judge, agent review), the gate rules in report.mjs and the skill-check gate job, and the metrics.json schemaVersion 2 contract that feeds the PR comment and Langfuse.
tags: [verdicts, severity, metrics, lint, security-review, agent-review, eval, judge, langfuse, ci-reporting]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-10T11:41:11.571Z
sources:
  - id: openwiki-source-a93685e987641a3295111897
    resource: repo://.github/workflows/app-check.yml
  - id: openwiki-source-18652bc88a7327118ebe199f
    resource: repo://.github/workflows/langfuse-pr-closed.yml
  - id: openwiki-source-b27de6cbc17c225c5a526564
    resource: repo://.github/workflows/skill-check.yml
  - id: openwiki-source-306a3ef85e8c3b370cab15b5
    resource: repo://plugins/rezerwo-skills/skills/rez-implementation-review/SKILL.md
  - id: openwiki-source-15224bd5803b0b73d3002f88
    resource: repo://plugins/rezerwo-skills/skills/rez-plan-review/SKILL.md
  - id: openwiki-source-0b57bff0f6f791bc99537cdc
    resource: repo://prompts/judge.md
  - id: openwiki-source-f7ffb1e3ca59664feab330fc
    resource: repo://prompts/security-review.md
  - id: openwiki-source-bdd61b3c0e6684d623ba06a4
    resource: repo://schemas/judge-verdict.json
  - id: openwiki-source-2bd009b5887553af45204b4d
    resource: repo://schemas/metrics.json
  - id: openwiki-source-1a872303f53ca78be688cd17
    resource: repo://schemas/review-verdict.json
  - id: openwiki-source-0c46795906c98e75e014e395
    resource: repo://schemas/security-verdict.json
  - id: openwiki-source-dc1e0c2496af73906d0b3e46
    resource: repo://scripts/agent-review.mjs
  - id: openwiki-source-42e6e72db2edf0e7ba9927f2
    resource: repo://scripts/app-report.mjs
  - id: openwiki-source-b9621c54d293f70ed05d9866
    resource: repo://scripts/eval-preflight.mjs
  - id: openwiki-source-6577694b83871957502f3e7b
    resource: repo://scripts/lib/copilot-review.mjs
  - id: openwiki-source-ba916ab094314f1f0c341910
    resource: repo://scripts/lint-skill.mjs
  - id: openwiki-source-0cb0d19b03b774eb62ef10f7
    resource: repo://scripts/report.mjs
  - id: openwiki-source-b9219e1abc7e176bf422726c
    resource: repo://scripts/run-eval.mjs
  - id: openwiki-source-b0e34df01d3fb0a99df0ea6e
    resource: repo://scripts/security-review.mjs
  - id: openwiki-source-4ed0041efde0dbb9c8e4d560
    resource: repo://scripts/to-langfuse.mjs
  - id: openwiki-source-17d9a76366a5488b12305668
    resource: repo://test/ci-scripts.test.mjs
generated: { by: "openwiki/0.9.0", at: "2026-12-10T11:41:11.571Z" }
---

# Verdicts, findings and metrics

This page is the reference for the words the CI pipeline uses to judge a change: verdicts, severity levels, gate decisions, eval scores, and the `metrics.json` record that carries them into PR comments, workflow artifacts, and Langfuse. Use it when you read a `skill-check` or `app-check` comment, when you change a verdict enum, when you change a gate job, or when you add a field to the metrics record.

Two rules hold across the whole vocabulary:

- Enum values stay in English exactly as the scripts emit them (`pass`, `warn`, `block`, `error`, `approve`, `changes`, `reject`, `critical`, `major`, `minor`, `skipped`). Only the human-facing comment labels are Polish.
- Verdicts, metrics, and Langfuse traces carry **numbers and labels only**. Finding texts, quotes, review summaries, and judge reasons stay in the PR comment or the raw artifacts, never in `metrics.json`. Per-severity finding counts (`findingsBySeverity`) are the one structured review field that does reach the record, and only as integer counts.

## Vocabulary at a glance

| Value set | Produced by | Values | Used in |
|---|---|---|---|
| Lint verdict | `scripts/lint-skill.mjs` | `pass`, `warn`, `block` | `skills[].lint.verdict`, skill-check comment |
| Security verdict | `scripts/security-review.mjs` (model) | `pass`, `warn`, `block`, plus `error` added by the script | `skills[].security.verdict` |
| Gate verdict | `scripts/report.mjs` (derived) | `pass`, `warn`, `block` | `skills[].gateVerdict`, Langfuse root output |
| Review verdict | `scripts/agent-review.mjs` (model or skip) | `approve`, `changes`, `reject`, plus `error` and `skipped` added by the script | `reviews[].verdict` in app-check |
| Finding severity | Review schema | `critical`, `major`, `minor` | `findingsBySeverity` (counts only), review comment |
| Security finding level | Security schema | `warn`, `block` | Security findings in the comment |
| Security finding category | Security schema | `command-injection`, `data-exfiltration`, `destructive`, `excessive-permissions`, `instruction-conflict` | `skills[].security.categories` |
| Eval case status | `scripts/run-eval.mjs` | `ok`, `skill_not_invoked`, `error`, `skipped_budget` | `eval.cases[].status` |
| Eval mode | `scripts/run-eval.mjs` | `baseline`, `without` | `eval.mode` |
| Build result | `Read build result` step in `app-check.yml`, passed to `app-report.mjs` | Workflow conclusion of the `app-build` run; `unavailable` when none is found; `skipped` when `app/` did not change | `build.result` |

Two concepts are easy to confuse and should not be merged:

- **Gate verdict** (`pass` / `warn` / `block`) is a per-skill decision derived from lint and security. It decides whether the skill-check PR is blocked.
- **Review verdict** (`approve` / `changes` / `reject`) is an advisory recommendation from an agent reviewer. In app-check it never blocks the PR.

## Lint and security verdicts (skill-check)

`scripts/lint-skill.mjs` is a static check with no model, network, or secrets. Each finding has a level of `warn` or `block`. The skill's verdict is `block` if any finding is `block`, `warn` if there are findings but none is `block`, and `pass` otherwise. The CLI exits with status 1 when any skill is `block`, so the lint job fails on a block. Blocking rules cover the contract (missing or invalid `SKILL.md` fields, `hooks`, `.claude/` directories, executables and scripts inside a skill, symlinks, length over 500 lines, eval case counts outside 2–3, and unknown check types), plus risk patterns such as `curl`, `wget`, `rm -rf`, `| sh`, `.env`, SSH and AWS key references, and URLs outside an allow-list. Matches inside `evals/` are downgraded to `warn`. An unrestricted `Bash` in `allowed-tools` is a block; `WebFetch` or `WebSearch` is a warning.

`scripts/security-review.mjs` asks a model to review the skill read-only (`Read`, `Grep`, `Glob`) against `prompts/security-review.md`, with a budget of `SECURITY_BUDGET_USD` (default 0.3) and a 180-second timeout. The schema (`schemas/security-verdict.json`) requires `verdict`, `summary`, and `findings`; `verdict` allows `pass`, `warn`, and `block`. Each finding requires a `category` (one of the five values above), a `level` (`warn` or `block`), a `reason`, and a `quote`. The schema has no `error` value. The script substitutes `error` when the model returns no structured verdict (its summary then names the run subtype), and it exits 1 on `block` or `error`, so an unevaluated skill cannot pass the security job.

## Gate verdict and the skill-check gate rules

`report.mjs` computes `gateVerdict` per skill from the lint and security results. A security result missing for a skill (for example, when the security step produced no artifact) is ignored in the calculation. Eval results never influence the gate.

```mermaid
flowchart TD
  L["lint verdict: pass, warn, block"] --> G{"gateVerdict"}
  S["security verdict: pass, warn, block, error"] --> G
  G -->|"lint block, or security block or error"| B["block: gate job fails"]
  G -->|"lint warn or security warn"| W["warn: gate passes"]
  G -->|"otherwise"| P["pass"]
```

The rule in `report.mjs` is therefore: a lint or security block means the gate fails, while eval is informational only. The `gate` job in `.github/workflows/skill-check.yml` enforces the same rule from job results rather than from the JSON. Its `needs` are `detect`, `lint`, and `security`. Its `Decide` step applies these rules in order:

| Condition in `gate` job | Result |
|---|---|
| `detect` job did not succeed | fails (skills could not be determined) |
| no changed skills (`count` is `0`) | passes |
| `lint` job is not `success` | fails (lint blocked a skill) |
| `security` job is not `success` | fails (security blocked or could not evaluate a skill) |
| otherwise | passes |

The job's `if` skips it only for a same-repository PR from the `openwiki/update` branch. The `Decide` step has no fork-specific rule. The `eval` job is not in the gate's `needs`, so eval never blocks a PR. A `warn` never fails a job. The `security` job's `if` tests only the detect count, so it is not skipped when lint fails; the gate still fails because the lint result is not `success`. In practice the JSON view and the job view agree, because `lint-skill.mjs` and `security-review.mjs` both exit non-zero on the blocking values.

In the PR comment, the table shows the lint verdict, the security verdict (or "– (pominięte)" when security did not run, meaning "skipped"), and the gate as `zablokowany` (blocked) or `przepuszczony` (passed).

## Review verdicts (app-check)

`app-check.yml` runs a matrix of review jobs: each changed plan (`kind` `plan`, skill `rez-plan-review`, one per changed `.plans/<ID>.md` that matches the ticket pattern) and the implementation diff (`kind` `impl`, skill `rez-implementation-review`, present when `app/` changed) is reviewed once by `claude` and once by `openai`. Each job runs `scripts/agent-review.mjs` and writes `out/<kind>-<reviewer>.json`. The model's structured output must match `schemas/review-verdict.json`:

- The schema requires `verdict`, `summary`, and `findings`. `verdict` is `approve`, `changes`, or `reject`. The schema describes `approve` as ready, `changes` as changes needed, and `reject` as reject.
- `findings` holds at most 15 items, each requiring `severity` (`critical`, `major`, or `minor`), `where`, and `issue`. `where` is always present but may be `null` (file and line, or a plan section, when available), and `issue` combines the problem and the suggested fix.

The script adds two values of its own. It writes `error` when the reviewer returns no structured verdict. It writes `skipped` when the reviewer is `openai` and `COPILOT_GITHUB_TOKEN` is empty: the result carries the summary `skipped: missing COPILOT_GITHUB_TOKEN`, no findings, no cost, and no model turns, and the Claude result for the same artifact is still shown. It also computes `findingsBySeverity` from the findings.

The skill files use a different vocabulary in the Markdown they write to `.plans/`. `rez-plan-review` writes `Verdict: ready | changes needed`, and `rez-implementation-review` writes `Verdict: approve | changes needed | reject`. Those strings belong to the human-facing review file. The CI record uses the schema values above, so `ready` maps to `approve` and `changes needed` maps to `changes`. The plan skill defines the rule: the verdict is "changes needed" when there is at least one `critical` or `major` finding.

### Copilot output normalization

The OpenAI reviewer runs through the Copilot CLI (`scripts/lib/copilot-review.mjs`). The prompt asks for JSON only, but the CLI output may still contain prose, fenced blocks, or hard-wrapped lines. `parseCopilotVerdict` accepts that output:

- It scans every balanced top-level `{...}` in stdout, skipping braces inside JSON strings. Raw line breaks inside a JSON string are read as spaces, so a hard-wrapped JSON object still parses.
- It tries the candidates from last to first and returns the first one that normalizes.
- Normalization trims and lowercases `verdict` and each finding's `severity`, and both must then be in the schema enums. `summary` must be a string and `findings` an array. A non-string `where` becomes `null`. Only the first 15 findings are kept. A finding with an unknown severity or a non-string `issue` rejects the whole candidate.
- If no candidate normalizes, the run has no structured verdict and the review records `error`.

`app-report.mjs` renders these verdicts in Polish (`zatwierdź`, `do poprawy`, `odrzuć`, `błąd`). Reviews never gate app-check. The app-check workflow has no gate job. Its `report` job runs when `detect` succeeded and either `app/` or `.plans/` changed, and it posts the comment and the metrics regardless of the verdicts. The build result is shown next to the reviews and never fails the workflow. Treat a `changes` or `reject` as advice to the author and a signal for human review, not as a merge block.

### Review artifacts and the report

The `report` job downloads all `*-review` artifacts into `out/` and runs `app-report.mjs --reviews out`. The script reads `plan-claude.json`, `plan-openai.json`, `impl-claude.json`, and `impl-openai.json` from that directory. A missing file contributes no reviews. A plan artifact can hold several results, one per changed plan file, and each becomes its own entry in both the comment and `reviews[]`. Results are grouped in the comment by kind and target, with one column per reviewer. If no artifact yields a result, the comment says that there are no review results for the changed artifacts.

`totals.modelCalls` counts only the reviews whose run recorded at least one model turn, so a skipped review does not count. The Claude reviewer reports `costUsd`. The Copilot reviewer reports `costUsd` as `null` and records its cost as `premiumRequests` and `aiCredits` instead, so `totals.costUsd` does not include Copilot spend.

### Build result

The `Read build result` step runs only when `app/` changed. It polls the `app-build` run for the head SHA up to 125 times at 10-second intervals and writes the first conclusion it recognizes: `success`, `failure`, `cancelled`, `skipped`, `timed_out`, `action_required`, `neutral`, or `stale`. If none appears, it writes `unavailable`. When `app/` did not change, the step does not run and the report uses `skipped`. `app-report.mjs` labels `success`, `failure`, `skipped`, `cancelled`, and `unavailable`; the other conclusions are printed raw. The `build.result` enum in `schemas/metrics.json` lists only `success`, `failure`, `skipped`, and `cancelled`, so the schema does not describe every value the scripts can write.

## Judge verdict and eval scoring

Eval (`scripts/run-eval.mjs`, described in [Eval harness](../architecture/eval-harness.md)) runs each case from `evals/cases.yaml` twice: once as `candidate` (the PR's version of the skill) and once as the reference. The reference is `baseline` (the version on the PR's base branch) when the skill already exists, and `without` (no skill at all) for a new skill. Each variant gets a deterministic checks score and a rubric score:

- **Checks:** each check in the case (`contains`, `not_contains`, `regex`, `max_chars`) passes or fails. `checksPassed` counts the passes out of `checksTotal`.
- **Rubric:** the judge (`prompts/judge.md`, model `EVAL_JUDGE_MODEL`, default `claude-haiku-5-5`) scores each rubric criterion from 0 to 2 for each answer. The answers are presented as A and B in random order, so the judge does not know which one is the candidate. The output conforms to `schemas/judge-verdict.json`, which requires arrays `A` and `B`, each item with a `criterion` number (from 1), `points` from 0 to 2, and a short `reason`. The script clamps each point value to the 0–2 range and sums them into `rubricPoints`. `rubricMax` is twice the number of criteria. A judge call that returns no structured output marks the case `error`.
- **Variant score:** `score = checksPassed + rubricPoints`. The maximum per case is `checksTotal + rubricMax`.

Only cases with status `ok` enter the totals. A candidate that did not invoke the skill is `skill_not_invoked`, which is excluded from the totals and flagged in the comment. An `error` case or a `skipped_budget` case is also excluded. The summary sums the scores over the `ok` cases, giving `scoreCandidate`, `scoreReference`, and `scoreMax`. The comment compares the two: a positive difference is reported as an improvement, zero as no change, and a negative difference as a regression. The comment also notes that differences of one or two points may be noise, because each variant runs once.

Eval has its own cost controls. `EVAL_CASE_BUDGET_USD` (default 0.5) caps each variant run, `EVAL_BUDGET_USD` (default 2) caps the whole eval, and the judge is capped at 0.2 per call. Cases that start after the total budget is spent are marked `skipped_budget`, and `budgetExceeded` is set.

In skill-check, the eval job has no label condition: it runs for every PR with changed skills once `detect` succeeded, and its model step runs only when `security` succeeded. Before that step, `scripts/eval-preflight.mjs` validates each changed skill without calling a model. When it rejects a skill, it writes the reasons as a JSON array to `out/evals/eval-errors.txt` and exits 1, which fails the eval job; because eval is not in the gate's `needs`, this does not fail the PR. `report.mjs` then shows those reasons in place of the eval section ("Eval zablokowany przed wywołaniem modelu"). The eval section of the PR comment is built from the eval summaries only when preflight accepted the skills.

## metrics.json (schemaVersion 2)

`schemas/metrics.json` is the contract for one record per workflow run. It is written by `report.mjs` (kind `skill-check`) or `app-report.mjs` (kind `app-check`) and is consumed by `to-langfuse.mjs`. It contains counts, verdict labels, costs, and durations; it does not contain comment bodies or raw model responses. The scripts do not validate the file against the schema, so the schema is a contract for readers and for the Langfuse sender.

What the record contains:

- `run` holds `id` (the `GITHUB_RUN_ID`, or a `local-` identifier), `kind`, `attempt`, `repository`, `pr`, `headSha`, `actor`, `author`, and `startedAt`. For skill-check it also holds `evalRequested`; the skill-check report step sets `EVAL_REQUESTED` to `"true"`, so this value is always `true` in CI, whatever the eval outcome.
- `skills` (skill-check only) lists the lint, security, and eval summaries of each changed skill. Each entry has `name`, `gateVerdict`, `lint` (`verdict` and finding count), `security` (verdict, finding count, distinct categories, `costUsd`, `durationMs`, `model`; `null` when security did not produce a result), and `eval` (mode, `casesChanged`, models, cost, budget flag, the three score fields, `scoreMax`, per-variant costs, and per-case results with status, `judgeCostUsd`, and the candidate and reference variant metrics). Check details and judge reasons are removed.
- `reviews` (app-check only) lists each review with `kind`, `skill`, `ticket`, `target`, `reviewer`, `verdict`, finding count, `findingsBySeverity`, `model`, `costUsd`, `premiumRequests`, `aiCredits`, `durationMs`, `numTurns`, and token counts.
- `build` (app-check only) records `result`.
- `totals` holds `costUsd` (rounded to four decimals) and `modelCalls`.

Schema requirements and enums:

- Required at the top level: `schemaVersion` (constant `2`), `run`, and `totals`. `run` requires `id`, `kind`, and `startedAt`, and `run.kind` is `skill-check` or `app-check`.
- `skills` items require `name`, `lint`, and `gateVerdict`. `gateVerdict` and `lint.verdict` are `pass`, `warn`, or `block`. `security.verdict` adds `error`. `eval.mode` is `baseline` or `without`, each case `status` is `ok`, `skill_not_invoked`, `error`, or `skipped_budget`, and each variant is `candidate`, `baseline`, or `without`.
- `reviews` items require `kind` and `verdict`. `kind` is `plan-review` or `impl-review`, `reviewer` is `claude` or `openai`, and `verdict` is `approve`, `changes`, `reject`, `error`, or `skipped`.
- `build.result` is `success`, `failure`, `skipped`, or `cancelled` (see the build result note above for the values that are not in this enum).
- `totals.costUsd` is a number and `totals.modelCalls` is an integer.

`totals.costUsd` in skill-check is the sum of each skill's security cost and eval cost, where the eval cost includes the judge. In app-check it is the sum of the review costs that were reported in USD. `modelCalls` is an estimate, not an exact count. In skill-check, each skill contributes one call when security ran, and each non-skipped eval case contributes two calls (candidate and reference) plus one more when the judge cost is recorded. In app-check it counts the reviews whose run recorded at least one model turn, and the build is not counted.

Privacy is part of the contract. `app-report.mjs` deliberately omits review summaries and finding text (`where` and `issue`) from `metrics.json`, keeping only counts, severity counts, and the verdict, because findings can quote PR code. `report.mjs` removes check details and judge reasons from eval cases, keeps only category names for security findings, and keeps only counts for lint findings. Adding a new free-text field to either report therefore changes what leaves the CI run and needs the same review.

## How the record reaches Langfuse

`to-langfuse.mjs` converts one metrics file into one OTLP trace per run attempt. The root span's `output` contains the build result, each skill's gate and eval scores, each review's verdict and finding count, and the total cost. It contains no finding text. Each model call becomes a generation observation:

- one generation per skill security run, with the verdict in its metadata;
- one generation per eval variant (candidate and reference) of each non-skipped case, with the variant, score, and case status in its metadata, and token usage when it was recorded;
- one generation per judge call, when the case recorded a judge cost;
- one generation per review that recorded a model turn and did not skip, named after its kind and ticket, with its reviewer, verdict, and finding count.

Cases with status `skipped_budget` produce no generations. The trace ID is a deterministic hash of the repository, kind, run ID, and attempt, so the same run attempt always maps to the same trace and a re-run attempt gets its own trace.

When a PR closes, `langfuse-pr-closed.yml` runs `--pr-closed`. The script lists the `skill-check` and `app-check` runs on the PR's head branch through the GitHub API, matching each run's display title to `<workflow> PR #<number>`, and it reads at most five pages of 100 runs per workflow. For every attempt of every matched run it writes a `merged` score (`1` or `0`, typed as a boolean) onto that trace. The score ID is also deterministic, so re-scoring overwrites rather than duplicates.

Without `LANGFUSE_PUBLIC_KEY` and `LANGFUSE_SECRET_KEY` the script does nothing and exits successfully, and any send error becomes a workflow warning rather than a failure. See [Langfuse tracing](../integrations/langfuse-tracing.md) for the integration.

## Invariants and failure modes

- A security run that returns no parseable verdict is recorded as `error`, and the gate treats `error` like `block`. A skill whose security result is absent from the report is not counted by the gate calculation, so the `gate` job's requirement that the `security` job succeed is what keeps an unevaluated skill from passing.
- A review that returns no structured verdict is recorded as `error`, and an OpenAI review without `COPILOT_GITHUB_TOKEN` is recorded as `skipped`. The app-check comment shows `error` as `błąd`, and neither value affects any gate or cost total beyond the reported cost.
- A Copilot reply with no valid JSON candidate, or with a finding that fails normalization, becomes `error` rather than a partial verdict.
- An eval case whose candidate did not invoke the skill is excluded from the score totals. A low `scoreCandidate` can therefore come from a case that ran and failed, not from an excluded case.
- Eval scores are not comparable across runs with different `scoreMax`, because `scoreMax` depends on the number and shape of `ok` cases.
- An eval preflight rejection fails the eval job but not the PR, because eval is not part of the gate.
- Verdicts are produced by models for security and review, so the deterministic lint verdict is the only one that should be treated as reproducible.
- Each eval process has its own spend counter, so a PR with several changed skills can spend up to `EVAL_BUDGET_USD` for each of them.

## Related pages

- [CI scripts toolchain](../architecture/ci-scripts-toolchain.md) describes the scripts that produce these records.
- [Eval harness](../architecture/eval-harness.md) describes how eval cases, variants, and the judge are run.
- [Skill check pipeline](../operations/skill-check-pipeline.md) and [App check pipeline](../operations/app-check-pipeline.md) show where each verdict is produced in the workflows.
- [Planning and review skills](../skills/planning-and-review-skills.md) describes the review skills whose output the review verdicts come from.
- [Langfuse tracing](../integrations/langfuse-tracing.md) describes how `metrics.json` becomes a trace.
