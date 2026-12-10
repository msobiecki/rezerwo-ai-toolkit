---
type: workflow
title: "Changing CI and scripts"
description: "How to change the automation of the rezerwo-skills repository safely: GitHub Actions workflows, scripts, prompts, JSON schemas and agent settings. Covers owner review, the trusted-base rule, skill content and PR code as data, local lint and test runs, and when to avoid paid model checks."
tags: [workflow, ci, github-actions, scripts, prompts, schemas, owner-review, trust-boundaries, local-verification]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-10T11:41:11.571Z
sources:
  - id: openwiki-source-1307a98427393d045f958ba3
    resource: repo://.github/CODEOWNERS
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
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-2bd009b5887553af45204b4d
    resource: repo://schemas/metrics.json
  - id: openwiki-source-1a872303f53ca78be688cd17
    resource: repo://schemas/review-verdict.json
  - id: openwiki-source-dc1e0c2496af73906d0b3e46
    resource: repo://scripts/agent-review.mjs
  - id: openwiki-source-ba7e5d3d8f71732d28f83746
    resource: repo://scripts/changed-skills.mjs
  - id: openwiki-source-b9621c54d293f70ed05d9866
    resource: repo://scripts/eval-preflight.mjs
  - id: openwiki-source-055d5583f92f94b19fde9794
    resource: repo://scripts/lib/claude.mjs
  - id: openwiki-source-6577694b83871957502f3e7b
    resource: repo://scripts/lib/copilot-review.mjs
  - id: openwiki-source-ed564a477d304253ef0915e4
    resource: repo://scripts/lib/review-models.mjs
  - id: openwiki-source-5f65992c08f424363e48d3b7
    resource: repo://scripts/lib/sandbox.mjs
  - id: openwiki-source-ba916ab094314f1f0c341910
    resource: repo://scripts/lint-skill.mjs
  - id: openwiki-source-b9219e1abc7e176bf422726c
    resource: repo://scripts/run-eval.mjs
  - id: openwiki-source-b0e34df01d3fb0a99df0ea6e
    resource: repo://scripts/security-review.mjs
  - id: openwiki-source-17d9a76366a5488b12305668
    resource: repo://test/ci-scripts.test.mjs
  - id: openwiki-source-eb634a8f92d7eeddb3b37838
    resource: repo://test/leak-probe.mjs
  - id: openwiki-source-6424660703e36ee75d6f59cc
    resource: repo://test/lint.test.mjs
generated: { by: "openwiki/0.9.0", at: "2026-12-10T11:41:11.571Z" }
---

# Changing CI and scripts

This page explains how to change the automation of the `rezerwo-skills` repository: the GitHub Actions workflows in `.github/workflows/`, the Node scripts in `scripts/`, the prompts in `prompts/`, the JSON schemas in `schemas/`, and the agent settings in `.claude/`. These files decide whether other pull requests pass, which prompts the model sees, and what the model may read. Treat them as security-relevant code. For edits that only touch one skill, use [Change a skill](./change-a-skill.md) instead.

Related pages: [CI scripts toolchain](../architecture/ci-scripts-toolchain.md), [Trust boundaries](../concepts/trust-boundaries.md), [Verdicts and metrics](../concepts/verdicts-and-metrics.md), [Skill check pipeline](../operations/skill-check-pipeline.md), [App check pipeline](../operations/app-check-pipeline.md), [Cost and limits](../operations/cost-and-limits.md), and [Local verification](../operations/local-verification.md).

## Ground rules

- **Owner review is required.** CODEOWNERS assigns review of `.github/`, `.claude/`, `app/.claude/`, `scripts/`, `prompts/`, `schemas/` and `fixtures/`, and of `package.json` and `package-lock.json`, to the repository maintainers. [AGENTS.md](../../AGENTS.md) states the same rule for `.github/`, `.claude/`, `scripts/`, `prompts/`, `schemas/` and `fixtures/`. The repository does not contain branch-protection settings, so whether GitHub enforces that review is a repository setting this wiki cannot confirm.
- **Commit messages are short and in English.** AGENTS.md asks for short commit messages written in English.
- **Skill content and PR code are data.** Scripts read skill files, eval cases and pull request code as data. A new CI step must never run anything from a skill directory. AGENTS.md states this prohibition explicitly.
- **The base commit decides.** In the PR-triggered review workflows (`skill-check` and `app-check`), the scripts, prompts, schemas, review skill and eval fixtures that judge a pull request come from the base commit. A change to those files is not judged by its own pull request's paid checks. It takes effect for later pull requests after it reaches the branch those pull requests target (normally `main`), so test it locally first. `toolkit-check` is the exception: it runs the pull request's own scripts and tests, without secrets.
- **Paid checks are for need, not routine.** AGENTS.md asks contributors not to run the security check, evals or agent review without a reason, because each call costs money. See [When not to run paid checks](#when-not-to-run-paid-checks).

## What a change affects

```mermaid
flowchart TD
    A["Edit .github, scripts, prompts, schemas or .claude"] --> B["npm ci, then npm run lint"]
    B --> C["npm test"]
    C --> D{"Did model behaviour change?"}
    D -->|No| G["Open PR for owner review"]
    D -->|Yes| E["Run one affected paid script locally"]
    E --> F{"Did sandbox or eval isolation change?"}
    F -->|Yes| H["npm run test:leak"]
    F -->|No| G
    H --> G
```

Caption: the decision path before opening a PR for an automation change. Free checks come first, and at most the one paid script that exercises the changed behaviour is run.

## The trusted base in review workflows

`skill-check` and `app-check` are triggered by `pull_request_target`, so their steps can read base-repository secrets. Each of them checks out two trees:

- `trusted/` at the base SHA, which supplies the scripts, prompts, schemas, the review skill and, for evals, the `fixtures/` directory;
- `pr/` at the head SHA, which supplies the changed skill directories, `app/`, `.plans/` and the diff. These are read as data and never executed.

Model-calling scripts locate their prompts and schemas relative to their own file (`ROOT` in each script), so running `trusted/scripts/...` loads `trusted/prompts` and `trusted/schemas`. The eval step passes `--fixtures trusted/fixtures`, and the Claude review reads the review skill from the base checkout. The practical consequence: editing a prompt, schema or fixture in a pull request does not change the verdicts that the same pull request receives.

`app-check` applies the same arrangement to its review job, which runs once per reviewer (see [Which workflow reacts to a change](#which-workflow-reacts-to-a-change)). The report jobs of both workflows read only the uploaded artifacts and the pull request metadata.

```mermaid
flowchart LR
    BASE["Base commit checkout trusted"] --> SCRIPTS["scripts, prompts, schemas, fixtures"]
    HEAD["PR head checkout pr"] --> DATA["changed skills, app, plans, diff"]
    SCRIPTS --> JUDGE["Lint, model and review steps"]
    DATA -->|read as data| JUDGE
    JUDGE --> REPORT["Report comment and metrics"]
```

Caption: the review steps take their code from the base checkout and only read the pull request content, so the judging logic is never changed by the pull request it judges.

## Rules for adding or editing steps

- **Never run anything from a skill directory.** Do not add a step that executes files under `plugins/*/skills/*`. Several existing checks back this rule: `lint-skill.mjs` blocks scripts, executables, hook files, `.claude/` directories, symbolic links and a `hooks` declaration in a skill; `eval-preflight.mjs` rejects dynamic command syntax and unknown frontmatter fields; and the sandboxed model copies disable hooks and skill shell execution. These checks protect the model step, but the prohibition itself applies to any CI step.
- **Keep secrets out of steps that run pull request code.** Today `toolkit-check` and `app-build` run pull request code without secrets. `ANTHROPIC_API_KEY` appears only in steps that call a model. `COPILOT_GITHUB_TOKEN` appears only in the OpenAI-reviewer step of `app-check`. Langfuse keys appear only in report, scoring and generation steps, and write-scoped tokens only in report jobs and the OpenWiki documentation job.
- **Do not add or widen exemptions.** `skill-check` and `app-check` skip their detection and gate jobs for same-repository pull requests whose head branch is `openwiki/update`. Changing that condition changes the trust boundary and needs the same review as any other security change.
- **Keep references pinned.** Every workflow pins actions to a full commit SHA with the version in a trailing comment. Paid steps pin the Claude Code CLI to `2.1.340`, and the Copilot CLI used by the OpenAI reviewer to `@github/copilot@1.0.124`. Keep both practices when editing.
- **Check the schema consumers.** Three verdict schemas define the structured output of one model step each: `security-verdict.json` for `security-review.mjs`, `judge-verdict.json` for `run-eval.mjs`, and `review-verdict.json` for `agent-review.mjs`. Renaming a field or changing an enum requires updating the script that reads the output and the report scripts that consume it. **Changes to parser or schema code change how review output is read.** The Copilot reviewer does not use a structured-output flag; it extracts JSON from free text and accepts an object only when it matches `review-verdict.json`, so a schema or parser change can turn valid-looking replies into errors. See [Verdicts and metrics](../concepts/verdicts-and-metrics.md). `schemas/metrics.json` is not loaded by any script in `scripts/`.
- **Keep report output free of raw model text.** Report and metrics outputs omit raw answers and neutralise `@` mentions. The tests in `test/` assert this, so do not weaken those assertions.

## Which workflow reacts to a change

| Workflow | Trigger and paths | Code it runs | Secrets in its steps | Model calls |
|---|---|---|---|---|
| `toolkit-check.yml` | `pull_request` to `main` for `.github/workflows/**`, `scripts/**`, `test/**`, `package*.json` | Pull request head: `npm ci --ignore-scripts`, `npm run lint`, `npm test` | None; `contents: read` | None |
| `skill-check.yml` | `pull_request_target` to `main`, `workshop-a` or `workshop-b`, all paths except `openwiki/**` | Base scripts; changed skill directories as data | `ANTHROPIC_API_KEY` in security and eval; Langfuse keys and token in report | Security and eval, only for changed skills |
| `app-check.yml` | `pull_request_target` to `main`, `workshop-a` or `workshop-b` for `app/**` and `.plans/**`, also on label changes | Base scripts; pull request content as data | `ANTHROPIC_API_KEY` in Claude reviews; `COPILOT_GITHUB_TOKEN` in OpenAI reviews; Langfuse keys and token in report | Plan review for changed plan files; implementation review when `app/` changed; each review runs once per reviewer |
| `app-build.yml` | `pull_request` to `main`, `workshop-a` or `workshop-b` for `app/**` | Pull request head application code | None; `contents: read` | None |
| `langfuse-pr-closed.yml` | `pull_request_target` on close to `main`, `workshop-a` or `workshop-b`, all paths except `openwiki/**` | Base scripts | Langfuse keys | None; only scores traces |
| `openwiki.yml` | `push` to `main` and manual dispatch | Code from `main` | `ANTHROPIC_API_KEY`, Langfuse keys, write permissions for the documentation PR | Yes, on merges that change paths outside `openwiki/` |

Path filters matter when you decide what to test:

- `toolkit-check` runs only for pull requests to `main`, and not for changes limited to `prompts/`, `schemas/`, `.claude/` or `fixtures/`. Run `npm test` locally for those.
- `skill-check` runs its detection job for almost every change, but `changed-skills.mjs` returns skills only for `plugins/*/skills/*` directories. A pull request that changes only `prompts/` or `schemas/` therefore gets no lint, security or eval step, and its gate passes. A skill directory whose name contains other characters makes `changed-skills.mjs` exit with an error, which fails detection and therefore the gate.
- `app-check` starts a plan review for every top-level `.plans/*.md` file the pull request changes, but `agent-review.mjs` reviews only plans whose names look like a ticket (for example `REZ-101`, `T-201` or `Z01`). Other files produce no review target.
- `openwiki.yml` regenerates the wiki on a push to `main` when any changed path lies outside `openwiki/`, and always when `openwiki/INSTRUCTIONS.md` changes. Merging a change to `scripts/` therefore also triggers model-calling documentation generation.

## Local verification

Run these after `npm ci` in the repository root, in this order:

```bash
npm run lint
npm test
```

- `npm run lint` runs `lint-skill.mjs` over every skill in `plugins/rezerwo-skills/skills/*`. It makes no model or network calls.
- `npm test` runs `node --test test/*.test.mjs`. It makes no model calls: `CLAUDE_BIN` lets the tests replace the `claude` executable with a stub. The tests cover the eval preflight, app report, Langfuse payloads, the agent review invocation, the Copilot verdict parser, reviewer model labels, the eval adapter and its workspace, changed-skill detection, the report output, and the lint contract rules.
- `npm run test:leak` runs `test/leak-probe.mjs`, which calls a real model and costs about 0.2 USD according to its header. It is not part of `npm test`. Run it only when the eval isolation changes, meaning `scripts/lib/sandbox.mjs`, `scripts/run-eval.mjs`, `scripts/lib/claude.mjs` or the deny rules.

The repository has no local linter for workflow YAML. The CI check for `toolkit-check` runs only lint and tests. Review workflow edits carefully and rely on the pull request run to validate them.

## When not to run paid checks

- **Workflow, documentation or refactoring changes** that `npm test` already covers do not need a paid run.
- **Prompt changes** justify one local run of the single affected script, for example `node scripts/security-review.mjs <one skill dir>` or `node scripts/agent-review.mjs --kind plan ...`. Do not run every eval for a script change.
- **Isolation tests** (`npm run test:leak`) are for sandbox or eval isolation changes only.
- **Budgets are per call or per run.** The security review defaults to 0.3 USD per skill (`SECURITY_BUDGET_USD`). The agent review defaults to 0.5 USD per review (`REVIEW_BUDGET_USD`), and a Copilot review is limited by `REVIEW_COPILOT_MAX_CREDITS` (default 1) instead. An eval gives each candidate and reference run up to 0.5 USD (`EVAL_CASE_BUDGET_USD`) and each judge call up to 0.2 USD; once total eval spend reaches 2 USD (`EVAL_BUDGET_USD`), the remaining cases are reported as skipped for budget. Check these caps before starting a run.
- **In CI**, a pull request without skill changes spends no skill budget, a plan review runs only for changed plan files, and an implementation review runs only for changed `app/` files. Merging any change outside `openwiki/` still regenerates the wiki, so it spends model budget.

## Failure semantics to preserve

- The `skill-check` gate fails when detection fails (including an unsafe skill name rejected by `changed-skills.mjs`), when lint did not succeed, or when the security review did not succeed for changed skills. Eval results do not gate a pull request, and eval runs only when the security step succeeded.
- A security verdict of `block` or `error` makes the script exit with code 1. An error is not treated as a pass.
- The eval job's preflight step rejects unsafe inputs before any eval model step runs. The job then skips its eval step and still uploads what it has. The security review job does not run this preflight.
- Eval failures for one skill are reported as a workflow warning, and the other skills continue.
- `app-check` has no gate job. Its agent review verdicts are advisory: `agent-review.mjs` exits 0 after writing its JSON, and exits 2 only for invalid usage.
- Langfuse export is best effort. Without keys nothing is sent, and a failed export does not block the pull request, because the `skill-check` gate does not depend on the report job.

When you change any of these behaviours, update the matching test in `test/` in the same pull request, and keep the change small enough for the owner review.
