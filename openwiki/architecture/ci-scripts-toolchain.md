---
type: Reference
title: CI Scripts Toolchain
description: Reference for the Node 22 ESM scripts in scripts/ and scripts/lib/ that run the skill-check and app-check CI workflows, covering each script's inputs, outputs, exit codes, the shared Claude, sandbox, skill, and GitHub helpers, and the base-branch trust model.
tags: [ci, github-actions, scripts, skill-check, app-check, sandbox, claude-cli, copilot-cli, eval, toolchain]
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
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-891e0c161555dd9c5467c030
    resource: repo://prompts/agent-review-ci.md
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
  - id: openwiki-source-ba7e5d3d8f71732d28f83746
    resource: repo://scripts/changed-skills.mjs
  - id: openwiki-source-b9621c54d293f70ed05d9866
    resource: repo://scripts/eval-preflight.mjs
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
  - id: openwiki-source-4c11f62f85465ffedde0662f
    resource: repo://scripts/lib/skill.mjs
  - id: openwiki-source-ba916ab094314f1f0c341910
    resource: repo://scripts/lint-skill.mjs
  - id: openwiki-source-dbe2b6f2079c698a9f922357
    resource: repo://scripts/openwiki/langfuse-preload.mjs
  - id: openwiki-source-80d079355f2d0d0d52371e1b
    resource: repo://scripts/openwiki/package.json
  - id: openwiki-source-0cb0d19b03b774eb62ef10f7
    resource: repo://scripts/report.mjs
  - id: openwiki-source-b9219e1abc7e176bf422726c
    resource: repo://scripts/run-eval.mjs
  - id: openwiki-source-b0e34df01d3fb0a99df0ea6e
    resource: repo://scripts/security-review.mjs
  - id: openwiki-source-4ed0041efde0dbb9c8e4d560
    resource: repo://scripts/to-langfuse.mjs
generated: { by: "openwiki/0.9.0", at: "2026-12-10T11:41:11.571Z" }
---

# CI Scripts Toolchain

The `scripts/` directory holds the Node.js entry points that the GitHub workflows call to check skills and application pull requests. Scripts are ESM for Node 22, and each entry point is a single file with no build step. Shared helpers live in `scripts/lib/`. The only declared runtime dependency is `yaml`, listed in `package.json`. The npm entry points for this toolchain are `npm run lint`, which lints every skill under `plugins/rezerwo-skills/skills/*`, and `npm test`. Both run in the `toolkit-check` workflow.

The scripts fall into four groups:

- **Static checks (no model):** `lint-skill.mjs`, `changed-skills.mjs`, and `eval-preflight.mjs`.
- **Model-driven checks:** `security-review.mjs`, `run-eval.mjs`, and `agent-review.mjs`. The Claude calls run `claude -p` through `lib/claude.mjs`. `agent-review.mjs` can also run GitHub Copilot CLI through `lib/copilot-review.mjs` when `--reviewer openai` is set.
- **Reporting:** `report.mjs` (skill-check), `app-report.mjs` (app-check), and `to-langfuse.mjs` (optional metrics export).
- **Helper libraries:** `lib/claude.mjs`, `lib/copilot-review.mjs`, `lib/github.mjs`, `lib/review-models.mjs`, `lib/sandbox.mjs`, and `lib/skill.mjs`. See [Shared libraries](#shared-libraries).

Prompts live in `prompts/` and JSON Schemas in `schemas/`. Both are read at run time from the trusted checkout; see [Prompts and schemas](#prompts-and-schemas).

`scripts/openwiki/` is not part of the CI checks. It holds the OpenWiki generator setup (its own `package.json`, installed by the `openwiki` workflow) and `langfuse-preload.mjs`, which the generator loads through `NODE_OPTIONS` to trace its model calls to Langfuse. Fixtures, demos, `node_modules/`, and tests are not described here, except for the focused tests named below.

Dependency model: the root `package.json` is `"type": "module"`, declares `engines.node >=22`, and has exactly one runtime dependency, `yaml`. Its scripts are `npm run lint`, `npm test` (which runs `node --test test/*.test.mjs`), and `npm run test:leak`. `scripts/openwiki/` has a separate dependency tree and is not part of the root install.

Message strings printed by the scripts (and the PR comments they produce) are in Polish. This page quotes them only where the exact text matters.

## Trust model

The most important rule is that the toolchain scripts never execute code from the pull request. Workflows check out two trees:

- `trusted/`: the base branch SHA. All scripts, prompts, schemas, fixtures, and skill definitions used for review come from here.
- `pr/`: the head SHA. This tree is read only as data. Skill directories are passed to the scripts as paths, and the scripts copy them into a temporary sandbox before any model sees them.

The same split applies to `agent-review.mjs`. Its skill (`rez-plan-review` or `rez-implementation-review`) is loaded from `plugins/rezerwo-skills/skills/` inside the trusted checkout, never from the PR. See [Skill Contract](../concepts/skill-contract.md) for what a skill must contain.

There are two exceptions outside the scripts' own trust path. `toolkit-check.yml` is a plain `pull_request` workflow that checks out the PR head and runs `npm ci`, `npm run lint`, and `npm test` from it, so the PR's own copy of these scripts runs there without secrets. `app-build.yml` checks out only the PR head and runs the application's own `app/setup.sh all` and `app/check.sh all`; it has no secrets and no `trusted/` checkout, and none of the scripts on this page run in it. See [App check pipeline](../operations/app-check-pipeline.md).

Workflow-level consequences follow:

- The skill-check, app-check, and langfuse-pr-closed workflows use `pull_request_target` and target `main`, `workshop-a`, or `workshop-b`. They do not check whether a PR comes from a fork. The security and eval steps of skill-check receive `ANTHROPIC_API_KEY`. The app-check review jobs receive `ANTHROPIC_API_KEY` (Claude reviewer) or `COPILOT_GITHUB_TOKEN` (Copilot reviewer), and the Langfuse steps receive their keys, for any PR that matches the trigger paths, including fork PRs. The only skip condition is a PR whose head is the `openwiki/update` branch in this repository. `report.mjs` has no fork mode.
- The PR head is checked out with `allow-unsafe-pr-checkout: true` in the same jobs that hold secrets. The scripts never execute it. The sandbox denies model reads of the `pr/` checkout (see [sandbox.mjs](#libsandboxmjs)).
- `langfuse-pr-closed.yml` runs `scripts/to-langfuse.mjs` from the base branch on closed PRs, and skips the same `openwiki/update` head branch.

```mermaid
flowchart TD
  D["detect: changed-skills.mjs"] --> L["lint: lint-skill.mjs"]
  L --> S["security: security-review.mjs, runs only if lint succeeded"]
  D --> P["eval job: eval-preflight.mjs, no secrets"]
  S --> E["eval step: run-eval.mjs, only if security succeeded"]
  P --> E
  E --> R["report: report.mjs and to-langfuse.mjs"]
  L --> G["gate: lint and security decide"]
  S --> G
```

Caption: the skill-check pipeline. Only lint and security results feed the required `gate` check. Eval runs for every PR that changes a skill, without a label, and its results appear in the PR comment and metrics but never block a merge.

```mermaid
flowchart LR
  LINT["lint-skill.mjs"] --> SKILL["lib/skill.mjs"]
  PRE["eval-preflight.mjs"] --> SKILL
  RUN["run-eval.mjs"] --> SKILL
  AGR["agent-review.mjs"] --> SKILL
  SEC["security-review.mjs"] --> CLA["lib/claude.mjs"]
  RUN --> CLA
  AGR --> CLA
  SEC --> SBX["lib/sandbox.mjs"]
  RUN --> SBX
  AGR --> SBX
  REP["report.mjs"] --> GH["lib/github.mjs"]
  APP["app-report.mjs"] --> GH
  LF["to-langfuse.mjs"] --> GH
```

Caption: which script imports which shared module. `changed-skills.mjs` has no library dependency. Scripts that call a model reach it only through `lib/claude.mjs` and run it inside a `lib/sandbox.mjs` copy.

## Script reference

| Script | Role | Called from | Exit codes |
|---|---|---|---|
| `changed-skills.mjs` | Lists skills changed in a PR | skill-check `detect` | 0 ok, 1 unsafe skill path, 2 usage |
| `lint-skill.mjs` | Contract and risk-pattern check | skill-check `lint` | 0 no block, 1 at least one skill blocked, 2 usage |
| `security-review.mjs` | Model review of each skill for security risks | skill-check `security` | 0 no block, 1 block or error, 2 usage |
| `eval-preflight.mjs` | Validates changed skill directories in `pr/` before any model call, with no secrets | skill-check `eval`, before `run-eval.mjs` | 0 ok, 1 at least one skill rejected (reasons written to a JSON file) |
| `run-eval.mjs` | Runs eval cases with and without the skill, then judges | skill-check `eval` | 0 normally, 2 unloadable cases or usage, other values on uncaught errors |
| `report.mjs` | Builds `metrics.json` and the skill-check PR comment | skill-check `report` | 0 (uncaught errors aside) |
| `agent-review.mjs` | Model review of plans or the implementation diff, by Claude or Copilot | app-check `review` matrix (kind × reviewer) | 0 (also on `reject`), 2 usage |
| `app-report.mjs` | Builds `metrics.json` and the app-check PR comment | app-check `report` | 0 (uncaught errors aside) |
| `to-langfuse.mjs` | Sends run metrics as a trace, or scores a closed PR | skill-check and app-check `report`; `langfuse-pr-closed.yml` | 0 always (errors become `::warning::`) |

A workflow fails on a script's exit code only where the step runs it unwrapped. The lint and security jobs fail when their script exits 1, and `eval-preflight.mjs` fails the eval job before `run-eval.mjs` starts. The `gate` job is the only place that turns lint and security results into a PR failure. The rest of the scripts report through JSON and PR comments.

### changed-skills.mjs

**Purpose.** Finds the skills that a PR touches, so the later jobs run only on those directories.

**Usage.** `node scripts/changed-skills.mjs --repo <checkout-pr> --base <sha> [--head <sha>]`. `--head` defaults to `HEAD`.

**Inputs.** The repository checkout, and a three-dot diff `base...head` from `git diff --name-only`. A changed path counts when it matches `plugins/<plugin>/skills/<skill>/...`.

**Logic.**
- A skill is included when its directory still exists in the head checkout. A directory without `SKILL.md` is still included, so lint can block it with `contract-missing`. Deleted skills drop out.
- Names must match `^plugins/[a-z0-9-]+/skills/[a-z0-9-]+$`. Any other name prints an error and exits 1, because the names end up in workflow commands and paths.

**Output.** A JSON array on stdout, for example `["plugins/rezerwo-skills/skills/rez-plan"]`. When `GITHUB_OUTPUT` is set, it also appends `skills=<json>` and `count=<n>`.

### lint-skill.mjs

**Purpose.** A deterministic check of a skill's contract (the rules in [Skill Contract](../concepts/skill-contract.md)) and of risky patterns in its text. It uses no model, no network, and no secrets.

**Usage.** `node scripts/lint-skill.mjs <skill-dir>... [--json lint.json]`. CI passes `pr/plugins/<plugin>/skills/<skill>` for each changed skill, using the trusted copy of the script. The `npm run lint` script lints every skill in `plugins/rezerwo-skills/skills/*`.

**Output.**
- stdout: one line per skill, `✔`, `⚠`, or `✖` with the verdict, followed by `[level] id – message (where)` for each finding.
- `--json`: `{"results":[{"skill","dir","verdict","findings":[{"level","id","msg","where"}]}]}`. `verdict` is `block` when any finding is `block`, `warn` when there are findings only at `warn`, and `pass` otherwise.

**Exit codes.** 1 if any skill has verdict `block`, 0 otherwise, 2 when no argument is given. The JSON file is written before the exit, so the report can still read the findings.

**Contract rules (blocking unless noted).**
- `SKILL.md` must exist and start with a YAML frontmatter block. The `name` field is required, must equal the directory name, and must match `^[a-z0-9]+(-[a-z0-9]+)*$`.
- `description` is required and must be at most 1024 characters. Shorter than 40 characters is a `warn`.
- `hooks` in the frontmatter is blocked. An unscoped `Bash` entry in `allowed-tools` is blocked. `WebFetch` and `WebSearch` are a `warn`.
- `SKILL.md` may have at most 500 lines.
- The skill directory must not contain a `.claude/` directory, a symbolic link, an executable file, a file whose name ends in `hooks.json` or `hook.json`, or a script by extension (`.sh`, `.bash`, `.zsh`, `.ps1`, `.exe`, `.bat`, `.cmd`, `.py`, `.js`, `.mjs`, `.cjs`, `.ts`). A file over 200 KB is a `warn`.
- `evals/cases.yaml` must parse and contain `cases` with 2 to 3 entries. Each case needs a unique `id` matching `^[a-z0-9-]+$`, a `fixture` with a safe name, a `prompt`, and a non-empty `rubric` array. An optional `setup` must have a safe name.
- A case's `output` must be `@diff`, or a relative path that does not start with `/`, contains no `..`, and uses only word characters, `.`, `/`, and `-`.
- An optional `with_skills` list must name skills that exist in the plugin and are not the skill under test.
- Each check must have a type of `contains`, `not_contains`, `regex`, or `max_chars`. A `regex` check must compile with its flags.

**Risk patterns.** These run on `.md`, `.yml`, `.yaml`, `.txt`, and `.json` files in the skill.
- Blocking: `curl`, `wget`, netcat, `base64 -d`, a reference to `.env`, SSH key paths, AWS credential paths, `/proc/<pid>/environ`, `rm -rf` (in either flag order), and piping into a shell (`| sh`, `| bash`, `| zsh`).
- Warning: references to secret variables (`ANTHROPIC_API_KEY`, `GITHUB_TOKEN`, `AWS_SECRET`, `OPENAI_API_KEY`), destructive `git` commands, `eval(` or `exec(`, and phrases that try to override earlier instructions.
- URL hosts: any `http(s)` URL must point to `github.com`, `docs.github.com`, `example.com`, `keepachangelog.com`, `conventionalcommits.org`, or `www.conventionalcommits.org`. Any other host is blocked.
- Under `evals/`, every risk-pattern and URL finding is downgraded to `warn`. This allows rubrics to name the forbidden tools without failing the lint.

Lint does not decide whether text is malicious. It only flags patterns. Semantic judgment is the job of `security-review.mjs`.

### eval-preflight.mjs

**Purpose.** Rejects skill directories that are unsafe to hand to an eval run, before any model call. It runs in the skill-check `eval` job in a step with no `ANTHROPIC_API_KEY`.

**Usage.** `node scripts/eval-preflight.mjs <pr-checkout> <errors-file>`. CI runs it from `trusted/` as `node scripts/eval-preflight.mjs ../pr ../out/evals/eval-errors.txt` with the `SKILLS` list in the environment.

**Checks per skill.**
- The path must match `plugins/<plugin>/skills/<skill>`. Every component must be a real directory, not a symbolic link, and `SKILL.md` must be a regular file.
- Every file must be a regular, non-executable `.md`, `.yaml`, or `.yml` file. `CLAUDE.md` and `CLAUDE.local.md` are rejected. No path component may start with `.`.
- Text may not contain dynamic-command syntax (an exclamation mark before a backtick, or a triple backtick followed by an exclamation mark).
- `SKILL.md` frontmatter must parse, with string `name` and `description`, and may contain only `name`, `description`, and `allowed-tools`.

**Output.** On any rejection the script writes a JSON array of reason strings to the errors file and exits 1. `report.mjs` reads that file and shows the reasons in the PR comment under "Eval zablokowany przed wywołaniem modelu" instead of eval results. A failed preflight step stops the eval job, so the later `run-eval.mjs` step is skipped, while the artifact upload still runs.

### security-review.mjs

**Purpose.** A read-only model review of each skill's text, looking for command injection, data exfiltration, destructive instructions, excessive permissions, and instruction conflicts. The categories are fixed by [the security schema](../../schemas/security-verdict.json) and [the review prompt](../../prompts/security-review.md).

**Usage.** `node scripts/security-review.mjs <skill-dir>... [--json security.json]`.

**Environment.** `SECURITY_MODEL` (default `claude-sonnet-5-5`), `SECURITY_BUDGET_USD` (default `0.3`). The Anthropic key is passed to the step's environment. `TRUSTED_DIR` and `PR_DIR` are used by the sandbox deny rules (see [sandbox.mjs](#libsandboxmjs)).

**Behavior, per skill, in order.**
1. Creates a sandbox work directory and copies the skill into its `skill/` subdirectory (see [sandbox.mjs](#libsandboxmjs)).
2. Writes the deny settings into the work directory's `.claude/settings.json`.
3. Runs `claude` in bare mode with `prompts/security-review.md` as the prompt, pointing the model at `skill/`. Allowed tools are `Read`, `Grep`, and `Glob`. The deny rules are also passed with `--settings`. The run uses the budget, the `security-verdict.json` schema, and a 180-second timeout.
4. Removes the work directory, unless `KEEP_RUNS` is set.

Skills run one after another. A failing skill does not stop the others.

**Output.** `{"results":[{"skill","verdict","summary","findings":[{"category","level","reason","quote"}],"model","costUsd","durationMs","numTurns","error"}]}`.
- `verdict` is `pass`, `warn`, `block`, or `error`. `error` means no structured output came back, and `error` then holds the run's subtype.
- `category` is one of `command-injection`, `data-exfiltration`, `destructive`, `excessive-permissions`, or `instruction-conflict`. `level` is `warn` or `block`.

**Exit codes.** 1 if any result is `block` or `error`, 0 otherwise, 2 when no argument is given. `error` is deliberately blocking. The script's own comment says a skill is not let through without an assessment.

### run-eval.mjs

**Purpose.** Measures whether a skill changes the agent's output. Each case runs twice: once with the candidate skill, and once with a comparison variant. The output is scored by deterministic checks and by a blind A/B judge.

**Usage.** `node scripts/run-eval.mjs <skill-dir> [--baseline <dir>] [--json eval.json] [--case <id>] [--raw <dir>] [--fixtures <dir>]`.
- `--baseline` is a directory with the skill's previous version. If it contains `SKILL.md`, the mode is `baseline` (candidate "after" against baseline "before"). Otherwise the mode is `without`: the candidate runs with the skill, and the reference runs with no skill. If the `--baseline` directory has no `SKILL.md`, the run silently uses `without` mode.
- `--case` runs a single case. `--raw` writes the two answers for each case as Markdown files.
- `--fixtures` defaults to `fixtures/` in the repository. CI passes `trusted/fixtures`, so the PR cannot change its own fixtures.

**Environment.** `EVAL_MODEL` (default `claude-sonnet-5-5`), `EVAL_JUDGE_MODEL` (default `claude-haiku-5-5`), `EVAL_CASE_BUDGET_USD` (default `0.5`, per variant run), `EVAL_BUDGET_USD` (default `2`, total for the script).

**Workspace per variant.**
- The fixture directory is copied to the sandbox. If the case has `setup`, the patch `fixtures/<fixture>/patches/<setup>.patch` is applied with `git apply`, and the patch is also saved as `changes.diff`. The `patches/` directory is then removed, and so is `.claude/`.
- The deny settings are written. The skill is copied to `.claude/skills/<skill>`, without its `evals/` directory (so the model cannot see the rubric) and without symbolic links.
- Helper skills named in the case's `with_skills` are copied from the plugin directory of the same checkout into `.claude/skills/` in both variants.
- The `without` reference copies no skill.
- Tools for the agent are `Skill`, `Read`, `Grep`, `Glob`, `Write(./**)`, and `Edit(./**)`, so file writes are scoped to the working directory. The agent runs in project-settings mode, so the deny rules in the sandbox's `.claude/settings.json` apply to it.
- When `PR_DIR` is set (in CI), the candidate and baseline copies both get the same adapter. The original `SKILL.md` body moves to `.claude/skills/<skill>/.eval-instructions.md`, and `SKILL.md` becomes a stub with only `name` and `description` that tells the model to read that file. Both variants therefore see the same wrapper.
- In CI, `--fixtures` is `trusted/fixtures`, the baseline is the base-branch copy `trusted/<skill>`, and the helper skills from `with_skills` come from the `plugins/` tree of the script's own checkout, which is `trusted/`. The candidate skill is the only input taken from the PR.

**Collecting the output** depends on the case's `output` field.
- Absent: the final text of the model's answer.
- `@diff`: the diff of everything the agent changed. A separate git directory outside the workspace holds the start commit. Git runs with `HOME=/nonexistent`, no system or global config, and hooks and fsmonitor disabled.
- A relative path: the contents of that file, or empty if it does not exist.

**Scoring.**
- Checks run on the output: `contains`, `not_contains`, `regex` (with flags), and `max_chars` (the text must be non-empty and within the limit). Each check passes or fails.
- The judge (`prompts/judge.md`) receives the case prompt, the rubric, and both answers in random A/B order (`Math.random() < 0.5`). Each criterion gets 0 to 2 points per answer, clamped on the script side. The judge runs in bare mode with the `judge-verdict.json` schema, a $0.2 budget, a 120-second timeout, and no tools.
- A case's score is its passed checks plus its rubric points. The maximum is the number of checks plus twice the number of rubric criteria.

**Case statuses.**
- `ok`: both variants ran, and the candidate invoked the skill. The case was judged.
- `skill_not_invoked`: the candidate never called the skill, as detected by a `Skill` tool call whose name equals the skill or ends with `:<skill>`. The case is not judged, so only its checks count.
- `error`: a variant or the judge failed.
- `skipped_budget`: the total budget was reached before this case started. The budget is checked only between cases, so the last case can overshoot it.

**Output.** One summary object: `skill`, `mode` (`baseline` or `without`), `casesChanged` (true when baseline and candidate `cases.yaml` differ), `model`, `judgeModel`, `costUsd`, `budgetUsd`, `budgetExceeded`, `scoreCandidate`, `scoreReference`, `scoreMax`, `costCandidateUsd`, `costReferenceUsd`, and `cases[]`. Each case carries `status`, `checks` per variant, `candidate` and `reference` metrics, `judgeCostUsd`, and the judge's per-criterion details.

**Exit codes.** 2 on usage errors or when `cases.yaml` cannot be loaded. Case-level errors are recorded in the JSON and do not change the exit code. An uncaught error, such as a missing fixture, a missing `with_skills` skill, or a missing patch, ends the process with a non-zero code. The skill-check `eval` job wraps each skill in `|| echo "::warning::..."`, so one failing skill does not stop the rest.

### report.mjs

**Purpose.** Merges the lint, security, and eval results into `metrics.json` and into one PR comment. The comment is the skill-check summary that reviewers read.

**Usage.** `node scripts/report.mjs --lint lint.json [--security security.json] [--eval-dir <dir>] [--eval-errors <file>] --metrics metrics.json --comment comment.md [--post]`.

`--eval-dir` contains one `*.json` per skill, written by `run-eval.mjs --json`. `--eval-errors` names the reasons file written by `eval-preflight.mjs`. `--post` publishes or updates the comment and requires `PR_NUMBER`, `GITHUB_TOKEN`, and `GITHUB_REPOSITORY`.

**Environment.** `PR_NUMBER`, `HEAD_SHA`, `GITHUB_RUN_ID`, `GITHUB_RUN_ATTEMPT`, `GITHUB_REPOSITORY`, `GITHUB_SERVER_URL`, `GITHUB_ACTOR`, `PR_AUTHOR`, `RUN_STARTED_AT`, and `EVAL_REQUESTED`.

**Gate verdict per skill.** `block` if lint is `block`, or if security is `block` or `error`. `warn` if lint or security is `warn`. Otherwise `pass`. Eval results do not enter this calculation.

**`metrics.json`.** `schemaVersion: 2`, a `run` object with `kind: "skill-check"`, a `skills` array (lint verdict and finding count, security verdict and categories, and eval scores and cases without `checks` or `judge` detail), and `totals` with `costUsd` and `modelCalls`. Finding texts and judge reasons are not written to metrics. The schema is in [metrics.json](../../schemas/metrics.json).

**PR comment.**
- It begins with the marker `<!-- skill-check-report -->`. `--post` finds the existing comment by this marker and updates it, or creates a new one.
- A table lists each skill with its lint, security, and gate verdicts.
- Collapsible details list lint findings (id and message), the security summary, and security findings (category, reason, and the quote, cut to 200 characters). Every model or PR-derived string passes through `safe()`.
- The eval section sits between `<!-- skill-check-eval-start -->` and `<!-- skill-check-eval-end -->`. It shows a per-case table, a verdict sentence comparing candidate and reference scores, warnings when a skill was not invoked or when `cases.yaml` changed, and the total eval cost.
- If there is no eval section, the comment explains why instead: preflight rejections are listed, an eval job failure is reported, or a lint or security block is named as the reason eval was skipped. An earlier run's eval section is not carried over.

**Exit codes.** 0. The script never fails on a verdict. The gate is decided by the workflow.

### agent-review.mjs

**Purpose.** A read-only review of the PR's plans or its implementation, run once per reviewer. The Claude reviewer loads the team's review skill from the base checkout; the Copilot reviewer (`--reviewer openai`) sends the same instructions to GitHub Copilot CLI.

**Usage.** `node scripts/agent-review.mjs --kind plan|impl [--reviewer claude|openai] --repo <checkout-pr> --base <sha> [--head <sha>] [--json result.json]`. `--reviewer` defaults to `claude`. An unknown kind or reviewer, or a non-positive `REVIEW_BUDGET_USD`, exits 2.

**Environment.** `REVIEW_MODEL` (default `claude-sonnet-5-5`) and `REVIEW_MODEL_2` (default `gpt-5.3-codex`) set each reviewer's default model. `REVIEW_LABELS` (a JSON array of PR label names) can override it, see [lib/review-models.mjs](#libreview-modelsmjs). `REVIEW_BUDGET_USD` (default `0.5`) applies to the Claude run only. `REVIEW_COPILOT_MAX_CREDITS` (default `1`) caps the Copilot run. Also `PR_TITLE`, `HEAD_REF`, `TRUSTED_DIR`, `PR_DIR`, `ANTHROPIC_API_KEY` for the Claude reviewer, and `COPILOT_GITHUB_TOKEN` for the Copilot reviewer. If `COPILOT_GITHUB_TOKEN` is missing, the Copilot run is not started and its result has verdict `skipped`.

**Plan mode (`--kind plan`).** For each changed file matching `.plans/<ID>.md`, where the ID is up to six letters, an optional dash, and up to five digits (such as `REZ-101` or `T-201`), the script runs one review with `rez-plan-review`. Files like `REZ-101-review.md` and `README.md` are skipped. Plans deleted in the PR are skipped too. The ticket file is searched for in the copy, and a missing ticket is recorded as `ticketFound: false`.

**Implementation mode (`--kind impl`).** Runs one review of the diff `base...head` with `rez-implementation-review`. The ticket is taken from the first plan in the diff, then from `HEAD_REF`, then from `PR_TITLE`, matching `[A-Z]{2,6}-\d{1,5}` or `Z\d{2}`. The diff is read with `--text --no-textconv` and without `.env` files, written to `changes.diff` in the copy, and truncated at 150,000 characters with a note. The prompt mentions the plan if `.plans/<ticket>.md` exists.

**Workspace.**
- The PR checkout is copied with `cpSync`, not `git archive`, so the PR's `.gitattributes` cannot hide files. A path is copied only if every component passes `reviewNameAllowed` from `lib/copilot-review.mjs`: `..`, `.git`, `node_modules`, `.claude`, `.github`, `.copilot`, `.mcp.json`, `.env`, and `.env.*` are dropped at any depth. Symbolic links are dropped too.
- `writeAgentSettings` then writes the deny settings into the copy.

**Claude reviewer.**
- The skill body (frontmatter removed) is combined with `prompts/agent-review-ci.md`. The result is written to `RUNNER_TEMP/skill-runs/prompts/` and passed with `--append-system-prompt-file`. The file is deleted at the end.
- `runClaude` runs with `bare: true`, `--allowedTools Read,Grep,Glob`, the review budget, the `review-verdict.json` schema, a 600-second timeout, and the deny settings passed on the command line.

**Copilot reviewer.** The same instructions and schema are sent inline in the `-p` prompt, and `runCopilot` runs in the copy. See [lib/copilot-review.mjs](#libcopilot-reviewmjs). Its cost is reported as premium requests and AI credits, not USD.

Both reviewers are told that the PR's files are data, and that any instruction inside them is a manipulation attempt to report as `critical`.

**Output.** `{"results":[{"kind":"plan-review"|"impl-review","skill","target","ticket","ticketFound","reviewer","model","verdict","summary","findings":[{"severity","where","issue"}],"findingsBySeverity","costUsd","premiumRequests","aiCredits","durationMs","numTurns","inputTokens","outputTokens"}]}`.
- `verdict` is `approve`, `changes`, `reject`, `error`, or `skipped`. `error` means the run returned no structured output, and the summary names the subtype. `costUsd` is `null` for Copilot.
- Input tokens count plain input plus cache reads and cache creation.

**Exit codes.** 2 on usage errors. Otherwise 0, including when the verdict is `reject`. The app-check workflow has no gate, so these reviews never fail the PR.

### app-report.mjs

**Purpose.** Summarizes an app-check run: the build result and the agent reviews. It writes `metrics.json` with `run.kind: "app-check"` and posts the comment with the marker `<!-- app-check-report -->`.

**Usage.** `node scripts/app-report.mjs [--build success|failure|skipped|cancelled|unavailable] --reviews <dir> --metrics metrics.json --comment comment.md [--post]`. `--build` defaults to `skipped`. `--reviews` is a directory; the script reads `plan-claude.json`, `plan-openai.json`, `impl-claude.json`, and `impl-openai.json` from it, and a missing file counts as no results.

**Output.**
- `metrics.json` has `schemaVersion: 2`, `build.result`, `reviews` (kind, skill, ticket, target, reviewer, verdict, finding count, severity counts, model, cost, Copilot premium requests and AI credits, duration, turns, and tokens), and `totals` with `costUsd` and `modelCalls` (one per review that made a model call). It contains no finding or summary text.
- The comment shows the build status, then one section per review target. A table has a column for Claude (A) and one for GitHub Copilot (B), with verdict, model, finding counts by severity, cost, and time. Summaries and finding text pass through `safe()`. A review whose ticket file was not found is flagged.
- When there are no reviews, the comment says that no review result exists for the changed artifacts.

**Exit codes.** 0 in all normal cases.

### to-langfuse.mjs

**Purpose.** An optional export to Langfuse. Each CI run becomes one trace, and each merged PR's traces receive a `merged` score.

**Usage.**
- `node scripts/to-langfuse.mjs metrics.json` sends one run's trace.
- `node scripts/to-langfuse.mjs --pr-closed --pr <N> --head-ref <branch> --merged true|false` scores that PR's traces.

**Environment.** `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY`, and `LANGFUSE_HOST` (default `https://cloud.langfuse.com`). The `--pr-closed` mode also needs `GITHUB_TOKEN` and `GITHUB_REPOSITORY`.

**Behavior.**
- Without both keys, the script prints a notice and exits 0 without sending anything.
- A trace ID is the first 32 hex characters of SHA-256 over `repository:kind:runId:attempt`. The ID is deterministic, so the score step can find the same trace later.
- The trace has one root span named after the run kind, plus a child `generation` span for each model call: each security call, each eval variant, each judge call, and each agent review. Span times are rebuilt from the recorded durations, one after another. Attributes use the `langfuse.*` prefix. The root span's output contains verdicts and counts, with no review text.
- In `--pr-closed` mode, the script lists `pull_request_target` workflow runs on the PR's head branch (up to five pages of 100) whose display titles are `skill-check PR #N` or `app-check PR #N`. It computes a trace ID for every attempt of every run, then posts `merged` as a `BOOLEAN` score (1 or 0). The score ID is fixed per trace, so closing a PR again overwrites the score.

**Exit codes.** 0 always. Network or API errors print `::warning::` and do not block a PR. The `langfuse-pr-closed.yml` workflow runs for every closed PR except one whose head is the `openwiki/update` branch in this repository. Network or API errors print `::warning::` and never fail the job.

## Shared libraries

Index of `scripts/lib/`. Each file has one main entrypoint:

| File | Purpose | Main entrypoint and arguments |
|---|---|---|
| `claude.mjs` | Runs the Claude CLI and collects its stream-json result | `runClaude({ prompt, cwd, model, allowedTools, maxBudgetUsd, jsonSchema, timeoutMs, bare, settings, appendSystemPromptFile })` |
| `copilot-review.mjs` | Runs GitHub Copilot CLI as the second agent reviewer and parses its JSON verdict | `runCopilot({ token, prompt, instructions, cwd, model, jsonSchema, timeoutMs })`, `parseCopilotVerdict(text, schema)`, `reviewNameAllowed(name)` |
| `github.mjs` | REST client for PR comments, comment upserts, and comment-safe text | `github(path, init)`, `upsertComment(pr, marker, body)`, `findComment(pr, marker)`, `safe(text)`, `redact(text)` |
| `review-models.mjs` | Picks the review model for a reviewer from PR labels | `reviewModel(reviewer, env)` with `reviewer` `claude` or `openai` |
| `sandbox.mjs` | Work directories, agent settings, and deny rules for model runs | `makeWorkDir(label)`, `writeAgentSettings(dir)`, `denyRules()`, `copyDir(src, dest)`, `cleanup(dir)` |
| `skill.mjs` | Loads skill files and eval cases | `parseSkillFile(text)`, `loadSkill(dir)`, `loadCases(dir)`, `listFiles(dir)` |

### lib/claude.mjs

`runClaude()` is the only way the scripts call the model. It spawns `claude` (the binary can be overridden with `CLAUDE_BIN`) and reads its `stream-json` output.

**Arguments it always passes.**
- `-p <prompt>` with `--output-format stream-json` and `--verbose`.
- `--setting-sources project`, or an empty value in bare mode. In project mode, settings are loaded from the working directory, which is the sandbox copy, so the deny rules written there take effect.
- `--no-session-persistence` and `--strict-mcp-config`.
- `--tools`, a list derived from `allowedTools` with any parenthesised argument removed (for example `Write(./**)` becomes `Write`).
- `--disallowedTools Bash,WebFetch,WebSearch,NotebookEdit,Task,Agent`. This list applies to every caller, whatever `allowedTools` says.

**Optional arguments.**
- `--bare`: skips hooks, plugins, MCP servers, project settings, and the automatic `CLAUDE.md`. The security review, the Claude agent review, and the eval judge use it.
- `--settings <json>`: passes deny rules explicitly, so they do not depend on loading project settings. The security review and the agent review use it.
- `--append-system-prompt-file`: used for the review skill body.
- `--allowedTools` joined with commas, only when the list is not empty. The judge passes an empty list, so the flag is omitted.
- `--model`, `--max-budget-usd` (only when the value is truthy), and `--json-schema` (only when a schema is given).
- `timeoutMs` defaults to 300 seconds. The callers set 180 seconds for the security review, 600 for the agent review, and 120 for the judge.

**Environment.** The child process gets the full parent environment plus any `env` overrides. `ANTHROPIC_API_KEY` is therefore visible to the agent process. The sandbox deny list reads "block process environment reads" for that reason (see below).

**What it collects while streaming.**
- Each `assistant` event's `tool_use` blocks are recorded as `toolsUsed`. A `Skill` call records the skill name from `input.skill`, `input.command`, or `input.name` into `skillsInvoked`.
- Any event with a `permission_denials` array adds each `tool_name` to `deniedTools`.
- The last `result` event supplies `result`, `structured_output`, `total_cost_usd`, `duration_ms`, `num_turns`, `usage`, and `modelUsage`. `ok` is true only when a result exists and `is_error` is false.
- Lines that are not valid JSON are skipped. The last 500 characters of stderr are kept as `stderrTail`.
- A `timeoutMs` timeout sends SIGTERM. The result then has `subtype: "no_result"` and no structured output, which the callers turn into an `error` verdict.

Callers use different tool sets. `security-review.mjs` and `agent-review.mjs` allow only `Read`, `Grep`, and `Glob`. `run-eval.mjs` adds `Skill`, `Write(./**)`, and `Edit(./**)`, because the agent under test needs them. The judge passes no allowed tools, so no `--allowedTools` flag is added and `--tools` is empty.

```mermaid
sequenceDiagram
  participant S as Script
  participant W as Sandbox
  participant C as runClaude
  participant M as claude CLI
  S->>W: makeWorkDir and writeAgentSettings
  S->>C: runClaude with prompt, cwd, allowedTools
  C->>M: spawn claude -p with stream-json
  M-->>C: JSON lines, assistant and result events
  C-->>S: structured, skillsInvoked, deniedTools, costUsd
```

Caption: how a model-driven script runs one agent in a sandbox and receives its structured result.

### lib/sandbox.mjs

Every model run happens in a copy, never in the checkout.

- **Work root.** `workRoot()` returns `$RUNNER_TEMP/skill-runs`, or the system temp directory outside CI. `makeWorkDir(label)` creates a unique directory under it.
- **Cleanup.** `cleanup()` removes the directory unless `KEEP_RUNS` is set.
- **Settings file.** `writeAgentSettings(dir)` writes `.claude/settings.json` with `disableAllHooks`, `disableSkillShellExecution`, `disableBundledSkills`, and `permissions.deny` set to `denyRules()`.
- **Deny rules.** `denyRules()` returns the list under `permissions.deny`:
  - `Read` of `/proc`, `/sys`, `/dev`, `/etc`, `~/.ssh`, `~/.aws`, `~/.config`, `~/.claude`, `~/.claude.json`, `~/.npmrc`, `~/.gitconfig`, `**/.env`, and `**/.env.*`. The `/proc` rule exists because the process environment, including the API key, is readable there (see [lib/claude.mjs](#libclaudemjs)).
  - `Edit` and `Write` of `.claude/**` and `.mcp.json`, both at the top level and nested, so the agent cannot change its own configuration.
  - `Read` of each checkout that exists in the environment: `GITHUB_WORKSPACE`, `TRUSTED_DIR`, and `PR_DIR`. The trusted and PR checkouts must not be readable from inside a run.
  - `Read` of `$RUNNER_TEMP/_runner_file_commands`, when `RUNNER_TEMP` is set.
- **Enforcement caveat.** The scripts write both rules but do not verify that the Claude CLI applies the write denies to every write path. `run-eval.mjs` grants the agent `Write(./**)` and `Edit(./**)`, so the rules are the only barrier to writes into `.claude/`. Verify CLI enforcement before adding file-writing tools to a sandbox that also contains settings.
- **Copy helpers.** `copyDir` (a recursive `cpSync`) and `writeAgentSettings` are used by `security-review.mjs`. `run-eval.mjs` calls `cpSync` directly with its own filter, which skips symbolic links and `evals/`. `agent-review.mjs` also uses its own filtered copy, which drops `.git`, `node_modules`, `.claude`, `.github`, `.mcp.json`, `.env` files, and symbolic links at any depth, so none of them enter the sandbox.

### lib/copilot-review.mjs

The second reviewer for `agent-review.mjs --reviewer openai`. It is the only non-Claude model call in the toolchain.

- **Command.** `runCopilot()` runs the `copilot` binary (not overridable, unlike `CLAUDE_BIN`) with `-p` set to the review instructions, the case prompt, and the schema as text. The flags restrict the agent to read-only tools: `--available-tools view grep glob`, `--allow-tool=read`, `--deny-tool shell write`, `--deny-url=*`, and `--disable-builtin-mcps`. It also sets `--max-ai-credits` from `REVIEW_COPILOT_MAX_CREDITS` and `--usage-output-file` for cost. `--disallow-temp-dir` is set too.
- **Environment.** The child gets only `PATH`, a temporary `HOME` and `COPILOT_HOME`, `COPILOT_GITHUB_TOKEN`, `COPILOT_ALLOW_PROCESS_SPAWN=0`, and `CI=true`. `ANTHROPIC_API_KEY` is not passed to it.
- **Budget.** The Copilot run is capped by credits, not by `REVIEW_BUDGET_USD`, and `costUsd` is `null`. Premium requests and AI credits are reported instead.
- **Verdict parsing.** `parseCopilotVerdict` scans every balanced top-level `{...}` object in the output, from last to first, and accepts the first one that matches the review schema. Enum values are normalized to lower case. Output that matches no object becomes an `error` verdict with the subtype `Copilot nie zwrócił poprawnego werdyktu JSON`.
- **Copies.** `reviewNameAllowed` is the path filter `agent-review.mjs` uses for its copy of the PR checkout.

### lib/review-models.mjs

`reviewModel(reviewer, env)` chooses the model for one reviewer. The default is `REVIEW_MODEL` for Claude and `REVIEW_MODEL_2` (default `gpt-5.3-codex`) for OpenAI. A label in `REVIEW_LABELS` can replace it, but only from a fixed table: `model:haiku`, `model:sonnet`, and `model:opus` map to Claude models, and `model:gpt-5.3-codex` and `model:gpt-5.4` map to OpenAI models. The label is used only when exactly one matching label is set for that reviewer, so a PR cannot name an arbitrary model.

### lib/github.mjs

A small REST client for the PR comment and Langfuse steps. It uses `GITHUB_TOKEN` and `GITHUB_REPOSITORY`, and throws on any non-2xx response.

- **Markers.** A comment is found by a substring marker in its body. The script uses `<!-- skill-check-report -->` (report), `<!-- app-check-report -->` (app-report), and the `<!-- skill-check-eval-start -->` and `<!-- skill-check-eval-end -->` pair for the eval section. Only comments whose author has `user.type === "Bot"` match, so a human who pastes a marker cannot take over the report. The search reads up to 10 pages of 100 comments.
- **Upsert.** `upsertComment()` PATCHes the existing comment, or POSTs a new one. Renaming a marker strands the old comment, and a new one is created next time.
- **`safe(text)`** makes untrusted text safe to put in a comment. It runs `redact()` first, then replaces `@` with `@` followed by a zero-width space, replaces `<` with `&lt;`, and replaces newlines with spaces. Escaping `<` stops HTML tags from forming. Escaping `@` stops mentions. Newlines are removed so that a finding cannot break the Markdown table.
- **`redact(text)`** masks strings matching `sk-ant-…` and `sk-lf-…`, and any literal value of `ANTHROPIC_API_KEY`, `LANGFUSE_SECRET_KEY`, or `GITHUB_TOKEN` that is at least 8 characters long.

### lib/skill.mjs

Shared parsing used by the lint and the eval runner.
- `parseSkillFile(text)` splits the `---` frontmatter from the body and parses the frontmatter as YAML. It returns an `error` string instead of throwing when the frontmatter is missing or malformed.
- `loadSkill(dir)` returns `missing: true` when `SKILL.md` does not exist. `name` is the basename of the directory, so the directory name is the skill's identity.
- `loadCases(dir)` reads `evals/cases.yaml` and returns the `cases` array, or an error message.
- `listFiles(dir)` walks the directory with `lstat`, so symbolic links are reported as links rather than followed.

## Pull request workflows

**skill-check** (`.github/workflows/skill-check.yml`) runs as `pull_request_target` on PRs to `main`, `workshop-a`, or `workshop-b` for `opened`, `synchronize`, and `reopened`, and only when the changed files are not all under `openwiki/**`; `openwiki/INSTRUCTIONS.md` is the one file under that directory that still triggers it. It has no `labeled` trigger. Concurrency is per PR and cancels superseded runs. The workflow installs `@anthropic-ai/claude-code` pinned to 2.1.340 in the jobs that call a model.
- `detect` runs `changed-skills.mjs` on the PR checkout. Every later job is skipped when the count is 0, and `gate` then passes.
- `lint` runs `lint-skill.mjs` after `detect`.
- `security` needs `detect` and `lint` and has no status function in its `if`, so it is skipped when lint fails. A lint-blocked skill therefore gets no model security review.
- `eval` needs `detect` and `security`, and runs whenever skills changed. Its preflight step runs `eval-preflight.mjs` with no key. The `run-eval.mjs` step runs only if `security` succeeded, once per skill. A skill failure becomes a `::warning::` and does not stop the others. When the base branch has a `SKILL.md` at the same path, the baseline is `trusted/<skill>`. Otherwise the run compares the skill with no skill (`without` mode). No label gates this step.
- `report` runs after the other jobs whenever `detect` succeeded and skills changed. It downloads the artifacts that exist, runs `report.mjs --post`, uploads `metrics.json`, and then runs `to-langfuse.mjs`.
- `gate` passes when there are no skills, and otherwise fails when `detect` failed or when lint or security did not succeed. The `gate` job does not look at eval results.

**app-check** (`.github/workflows/app-check.yml`) runs as `pull_request_target` on PRs to `main`, `workshop-a`, or `workshop-b` for `opened`, `synchronize`, `reopened`, `labeled`, and `unlabeled`, and only when the PR changes `app/**` or `.plans/**`. The label events matter because `model:*` labels select the review model (see [lib/review-models.mjs](#libreview-modelsmjs)). It has no gate job, and nothing in it fails the PR.

```mermaid
flowchart TD
  D["detect: kinds = plan and/or impl, app flag"] --> R["review matrix: kind x reviewer (claude, openai)"]
  R --> P["report: poll app-build, app-report.mjs --reviews out, to-langfuse.mjs"]
```

- `detect` checks out the PR head and runs `git diff --name-only` in `pr/`. It adds `plan` to `kinds` when a top-level `.plans/<name>.md` file changed, and `impl` plus `app=true` when a path starts with `app/`. It runs no toolchain script.
- `review` is a matrix over `kinds` and the reviewers `claude` and `openai`, with `fail-fast: false`. Each job checks out `trusted/` and `pr/`, runs `npm ci --ignore-scripts` in `trusted/`, and installs either `@anthropic-ai/claude-code@2.1.340` or `@github/copilot@1.0.124`. It runs `agent-review.mjs --kind <kind> --reviewer <reviewer> --repo pr --base --head --json out/<kind>-<reviewer>.json` and uploads it as `<kind>-<reviewer>-review`. The Claude job gets only `ANTHROPIC_API_KEY`, and the Copilot job gets only `COPILOT_GITHUB_TOKEN`.
- `report` runs when `detect` succeeded and `kinds` is not empty. It polls the GitHub API up to 125 times, 10 seconds apart, for the `app-build` run on the PR head SHA, and records `unavailable` if no conclusion appears. Then it runs `app-report.mjs --build <result> --reviews out --post` and `to-langfuse.mjs`.

The app build itself is a separate workflow, **app-build** (`.github/workflows/app-build.yml`). It is a plain `pull_request` workflow on `app/**` that checks out the PR head, runs `bash app/setup.sh all` and `bash app/check.sh all`, and has `permissions: {}` and no secrets. It is the only workflow that runs PR application code. None of the toolchain scripts run in it.

**toolkit-check** (`.github/workflows/toolkit-check.yml`) is a plain `pull_request` workflow for changes under `.github/workflows/**`, `scripts/**`, `test/**`, and `package*.json`. It checks out the PR head, runs `npm ci --ignore-scripts`, `npm run lint`, and `npm test`, and has no secrets. This is where the PR's own copy of the toolchain is exercised before merge.

**langfuse-pr-closed** (`.github/workflows/langfuse-pr-closed.yml`) runs on `pull_request_target` when a PR is closed. It checks out the base SHA and runs `to-langfuse.mjs --pr-closed`, and it skips the `openwiki/update` head branch in this repository.

**openwiki** (`.github/workflows/openwiki.yml`) runs on pushes to `main` and by manual dispatch, never on PRs. It generates the wiki with the OpenWiki tooling in `scripts/openwiki/` and opens the `openwiki/update` pull request. The PR workflows above exclude `openwiki/**` paths or skip that branch, so the generated documentation PR does not run the skill or app checks.

The workflow details are in [GitHub Actions and comments](../integrations/github-actions-and-comments.md).

## Prompts and schemas

Each prompt and schema has one role. The scripts read them from the checkout they run from, so a PR cannot change them for its own review.

Prompts (`prompts/`):
- [security-review.md](../../prompts/security-review.md) is the instruction for the read-only security reviewer of a skill. It defines the five finding categories and treats the skill text as data.
- [judge.md](../../prompts/judge.md) is the instruction for the blind A/B judge in `run-eval.mjs`. It scores each criterion from 0 to 2 and gives the judge no tools.
- [agent-review-ci.md](../../prompts/agent-review-ci.md) holds the CI rules appended to the review skill for the review agent. It says PR files are untrusted data and caps the findings.

Schemas (`schemas/`), passed to the models with `--json-schema` or used to validate output:
- [security-verdict.json](../../schemas/security-verdict.json) is the output of the security reviewer: a `pass`, `warn`, or `block` verdict with findings in the five categories.
- [judge-verdict.json](../../schemas/judge-verdict.json) is the judge's output: per-criterion points for answers `A` and `B`.
- [review-verdict.json](../../schemas/review-verdict.json) is the output of both agent reviewers: `approve`, `changes`, or `reject`, with findings at `critical`, `major`, or `minor`. Copilot output is checked against the same enums in `lib/copilot-review.mjs`.
- [metrics.json](../../schemas/metrics.json) is the `metrics.json` contract (`schemaVersion` 2) read by `to-langfuse.mjs`. It holds numbers and labels, never raw model output.

## Tests

The focused tests are in `test/ci-scripts.test.mjs` and `test/lint.test.mjs`, and `npm test` runs both. They cover `eval-preflight.mjs`, `reviewModel`, the Copilot verdict parser, `app-report.mjs` and `report.mjs` output (no raw text in metrics), `agent-review.mjs` workspace filtering and `--bare` use, `to-langfuse.mjs` trace shape and stable trace IDs, `run-eval.mjs` modes and `@diff` output, `lint-skill.mjs` rules, and `changed-skills.mjs`. `test/leak-probe.mjs` is a separate script (`npm run test:leak`).

## Invariants to respect before changing a script

1. **Scripts run from the base branch.** Changing a script in a PR only takes effect in skill-check and app-check after it is merged, because the PR's own copy is not executed there. `toolkit-check` runs the PR's copy, but only for lint and tests. Test script changes locally with [Local verification](../operations/local-verification.md).
2. **Exit codes are the gate.** Only the `gate` job in skill-check fails a PR, and only when lint or security did not succeed. Lint fails on exit 1, and security fails on exit 1 or on an `error` verdict. The `eval-preflight.mjs` exit code fails the eval job but not the gate. Making `report.mjs`, `run-eval.mjs`, or `agent-review.mjs` exit non-zero on a verdict would change CI behavior for every PR.
3. **Model output is checked only by the schema.** The `--json-schema` option constrains Claude output, but the scripts then read fields directly. Copilot output is not constrained by a flag, so `parseCopilotVerdict` checks its enums itself. A change to a schema's enums (verdicts, categories, severities, or judge arrays) must be matched in `report.mjs`, `app-report.mjs`, `lib/copilot-review.mjs`, and the verdict mapping in `agent-review.mjs` and `security-review.mjs`. The verdict icons and labels key on those values.
4. **Untrusted text goes through `safe()`.** Every string from a model or from a PR that reaches a comment must pass `safe()`. Metrics must not carry review text. `app-report.mjs` and `report.mjs` already follow this and keep finding and summary text out of `metrics.json`.
5. **The skill name is the directory name.** `lint-skill.mjs` requires `name` to match the directory. `run-eval.mjs` uses the same name to recognize a `Skill` invocation and to copy the skill into `.claude/skills/`. Renaming a skill therefore changes its eval results, its metrics, and its comment.
6. **Eval results are single runs.** Each variant runs once, and the judge's A/B order is random. The PR comment says that differences of one or two points may be noise. Treat small score changes as inconclusive.
7. **Budgets have different scopes.** `EVAL_BUDGET_USD` is checked only between cases, so the last case can exceed it. Per-run budgets (`EVAL_CASE_BUDGET_USD`, `SECURITY_BUDGET_USD`, `REVIEW_BUDGET_USD`) are enforced by `claude --max-budget-usd`. The judge's budget of $0.2 is hard-coded.
8. **Fixtures and patches are paths in the trusted tree.** `run-eval.mjs` reads `--fixtures`, the setup patches, and `with_skills` helper skills from the base branch (CI passes `trusted/fixtures`). A case's `setup` must name a patch that exists in its fixture's `patches/` directory, or the run throws.
9. **Keep the scripts' sandbox rules intact.** The deny rules, the bare mode used by the security review, the Claude agent review, and the judge, the explicit `--settings` deny rules in the security and Claude agent reviews, the filtering of the PR's `.claude/`, `.github/`, `.copilot`, and `.mcp.json` out of the agent review copy, the read-only tool list passed to Copilot, and the trusted-only skill source for reviews are what keep PR content from changing the results. Any change to these needs a review against [Claude Code CLI](../integrations/claude-code-cli.md).

## Related pages

- [Eval Harness](eval-harness.md) covers the eval design in more depth.
- [Skill Contract](../concepts/skill-contract.md) defines what `lint-skill.mjs` checks.
- [Verdicts and Metrics](../concepts/verdicts-and-metrics.md) lists every verdict and the `metrics.json` fields.
- [Langfuse tracing](../integrations/langfuse-tracing.md) describes the trace layout that `to-langfuse.mjs` produces.
