---
type: guide
title: Quickstart and documentation map
description: Entry point to the rezerwo-skills wiki. Explains what the repository contains (nine Claude Code skills, CI checks, scripts, the .plans/ hand-off files and the app/ practice application), routes each task to the wiki page that covers it, gives a reading order, and lists the local commands and their costs.
tags: [quickstart, overview, navigation, skills, ci, local-development]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-10T11:41:11.571Z
sources:
  - id: openwiki-source-09160a15c85836458c6d2077
    resource: repo://.claude-plugin/marketplace.json
  - id: openwiki-source-1fe463fcf07912e5cdbb5a91
    resource: repo://.claude/settings.json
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
  - id: openwiki-source-566e993351b4fc9de152907f
    resource: repo://app/AGENTS.md
  - id: openwiki-source-2283ee02a968fecedf8ca3cf
    resource: repo://app/setup.sh
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-ff0fc3c16fd4fc3132052fcb
    resource: repo://plugins/rezerwo-skills/.claude-plugin/plugin.json
  - id: openwiki-source-7bf2faaada5149d10fa10c2a
    resource: repo://plugins/rezerwo-skills/skills/pr-comment-triage/SKILL.md
  - id: openwiki-source-865aac334dc4aa6cf6d70eb0
    resource: repo://plugins/rezerwo-skills/skills/rez-delivery/SKILL.md
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-dc1e0c2496af73906d0b3e46
    resource: repo://scripts/agent-review.mjs
  - id: openwiki-source-ba7e5d3d8f71732d28f83746
    resource: repo://scripts/changed-skills.mjs
  - id: openwiki-source-b0e34df01d3fb0a99df0ea6e
    resource: repo://scripts/security-review.mjs
  - id: openwiki-source-eb634a8f92d7eeddb3b37838
    resource: repo://test/leak-probe.mjs
generated: { by: "openwiki/0.9.0", at: "2026-12-10T11:41:11.571Z" }
---

# Quickstart and documentation map

This page is the entry point to the wiki for the `rezerwo-skills` repository. Read it first, then use the task table below to find the page for your task. Links point to wiki pages in this directory tree or to repository files.

## What this repository is

`rezerwo-skills` is a shared set of AI agent skills for the Rezerwo project, together with CI that checks the quality, security, and cost of those skills. It is also a workshop repository: it shows how a team maintains a skill set that many people edit, and how those skills support the flow from a ticket to a pull request.

The repository has four main systems:

| System | Location | What it is |
|---|---|---|
| Skills | [`plugins/rezerwo-skills/skills/`](../plugins/rezerwo-skills/skills/) | Nine skills in the `rezerwo-skills` plugin: `rez-delivery` (orchestrator for a whole ticket), `rez-plan`, `rez-plan-review`, `rez-implement`, `rez-implementation-review`, `pr-description`, `tests-from-criteria`, `decision-record`, and `pr-comment-triage` (numbers review comments and publishes only the ones the user accepts). |
| CI and scripts | [`.github/workflows/`](../.github/workflows/) and [`scripts/`](../scripts/) | Lint, security review, evals, agent review, reports, Langfuse export, and OpenWiki generation. Prompts and JSON schemas for model steps live in `prompts/` and `schemas/`. |
| Plans | `.plans/` | Hand-off files for each ticket, written in English: `<TICKET>.md` (plan), `<TICKET>-review.md` (plan review), and `<TICKET>-impl-review.md` (implementation review). See [Plan and hand-off artifacts](concepts/plans-and-handoff-artifacts.md). |
| Practice application | [`app/`](../app/) | Rezerwo, a room booking application (.NET 10 API and Next.js frontend) used for implementation exercises. It has its own rules in [`app/AGENTS.md`](../app/AGENTS.md) and its own generated wiki in `app/openwiki/`. See the [Rezerwo application](app/rezerwo-app.md) overview. |

For the full layout and the owner of each area, see [Repository overview](architecture/repository-overview.md).

## Two entry points

The repository is used in two ways. Both read the same skill files.

1. **Claude Code plugin.** [`.claude-plugin/marketplace.json`](../.claude-plugin/marketplace.json) publishes the plugin from `./plugins/rezerwo-skills`. The root [`.claude/settings.json`](../.claude/settings.json) enables `rezerwo-skills@rezerwo-skills` in this repository. Developers run `claude` in the repository root and use the `rez-*` skills, or `rez-delivery` to take a whole ticket through the flow. The skill list is in [Skill catalog](skills/skill-catalog.md); the orchestrator is described in [rez-delivery](skills/rez-delivery.md).
2. **CI.** The workflows in [`.github/workflows/`](../.github/workflows/) are summarized below. The event-to-workflow routing is:

```mermaid
flowchart LR
  PR[Pull request to main, workshop-a or workshop-b] --> SC[skill-check: plugin skill files changed]
  PR --> AC[app-check: app/ or .plans/ changed]
  PR --> AB[app-build: app/ changed]
  PR --> TC[toolkit-check: CI scripts, tests or package files changed]
  AB -->|build result read by| AC
```

   - `skill-check` runs on `pull_request_target` for pull requests to `main`, `workshop-a`, and `workshop-b` (opened, synchronize, reopened). Its jobs run `detect`, then `lint`, then `security` (model), then `eval` (model, once per changed skill), then `report`, and finally `gate`. The `eval` job is not gated by a label. `gate` fails only when `detect`, `lint`, or `security` did not succeed. Eval results do not affect `gate`. Detect and gate skip only a pull request whose head is the `openwiki/update` branch of this repository. See [Skill-check pipeline](operations/skill-check-pipeline.md).
   - `app-check` runs on `pull_request_target` when a pull request to `main`, `workshop-a`, or `workshop-b` changes `app/**` or `.plans/**`. Its `detect` job sets an `app` output (a file under `app/` changed) and a `kinds` list: `plan` for a top-level `.plans/*.md` change and `impl` for an `app/` change. The review matrix runs [`agent-review.mjs`](../scripts/agent-review.mjs) for each kind with two reviewers, `claude` and `openai`. The Claude reviewer may use only Read, Grep, and Glob. `app-check` does not build `app/`: its report job waits for the `app-build` result and posts one report comment. See [App-check pipeline](operations/app-check-pipeline.md) and [Review agent runtime](architecture/review-agent-runtime.md).
   - `app-build` runs on `pull_request` for pull requests that change `app/**`. It has no secrets and read-only permissions, runs `bash app/setup.sh all` and `bash app/check.sh all` on Linux, and is the only workflow that builds pull request application code. See [App-check pipeline](operations/app-check-pipeline.md).
   - `toolkit-check` runs `npm run lint` and `npm test` on pull requests to `main` that change `.github/workflows/**`, `scripts/**`, `test/**`, or `package*.json`. It makes no model calls. See [Local verification](operations/local-verification.md).
   - `openwiki` ([`.github/workflows/openwiki.yml`](../.github/workflows/openwiki.yml)) is the only OpenWiki workflow. It runs on every push to `main` (it has no path filter) and on manual dispatch. A push that changes any path outside `openwiki/`, or `openwiki/INSTRUCTIONS.md`, regenerates the wiki. The generator runs in `update` mode, or in `init` mode when `openwiki/index.md` is missing or `init` is chosen by hand. Generation does not commit to `main`: it opens or updates a pull request from the branch `openwiki/update` into `main`, and closes that pull request when the wiki has no changes. A push that changes files under `openwiki/` also redeploys GitHub Pages from `main`. There is no scheduled run. See [OpenWiki generation](operations/openwiki-generation.md).
   - `langfuse-pr-closed` runs when a pull request to `main`, `workshop-a`, or `workshop-b` is closed and adds the `merged` score to that pull request's Langfuse traces. See [Langfuse tracing](integrations/langfuse-tracing.md).

CI takes the scripts, prompts, and skills from the base commit of the pull request, not from the pull request itself. The pull request is checked out only as data. See [Trust boundaries](concepts/trust-boundaries.md).

## Generated wiki pages are not edited by hand

The `openwiki/` directory is generated by the OpenWiki workflow. Do not edit generated pages by hand. Change the source files, docs, or `openwiki/INSTRUCTIONS.md` instead, and let the workflow regenerate the wiki. The rules are in [`AGENTS.md`](../AGENTS.md) and [OpenWiki generation](operations/openwiki-generation.md).

## Task-to-page map

Use this table to choose the next page. Each row names one wiki page.

| Task | Read |
|---|---|
| Understand the overall layout, the owner of each area, and how the systems depend on each other | [Repository overview](architecture/repository-overview.md) |
| Understand a CI script (`scripts/`, `scripts/lib/`, `prompts/`, `schemas/`) before changing it | [CI scripts toolchain](architecture/ci-scripts-toolchain.md) |
| Understand how the eval compares versions, runs deterministic checks, uses a blind judge, and isolates fixtures | [Skill evaluation harness](architecture/eval-harness.md) |
| Understand how `agent-review.mjs` runs a plan or implementation review (skill source, workspace copy, ticket lookup, verdict schema, reviewer and model choice) | [Review agent runtime](architecture/review-agent-runtime.md) |
| Understand the `.plans/` convention: file names, which files CI reviews, and how plans link tickets and skills | [Plans and hand-off artifacts](concepts/plans-and-handoff-artifacts.md) |
| Understand what a skill must contain to pass lint and security checks | [Skill contract](concepts/skill-contract.md) |
| Understand the trust model for CI and PRs: trusted base, secrets per step, agent deny rules, and fork handling | [Trust boundaries](concepts/trust-boundaries.md) |
| Understand verdicts, finding severities, gate outcomes, and `metrics.json` | [Verdicts, findings and metrics](concepts/verdicts-and-metrics.md) |
| Find out what each of the nine skills does, its inputs, outputs, and tools | [Skill catalog](skills/skill-catalog.md) |
| Take one ticket through the whole flow with one command (plan, review, stop for approval, implementation, review, PR description) | [rez-delivery](skills/rez-delivery.md) |
| Read the planning and implementation skills (`rez-plan`, `rez-plan-review`, `rez-implement`, `rez-implementation-review`) in detail | [Planning and review skills](skills/planning-and-review-skills.md) |
| Read the helper skills (`pr-description`, `tests-from-criteria`, `decision-record`, `pr-comment-triage`) | [Helper skills](skills/helper-skills.md) |
| Go from a ticket to a pull request step by step with the `rez-*` skills | [Ticket to pull request](workflows/ticket-to-pr.md) |
| Change a skill (edit `SKILL.md` or `evals/cases.yaml`, run lint, open a PR, read the eval report) | [Change a skill](workflows/change-a-skill.md) |
| Change CI workflows, `scripts/`, `prompts/`, or `schemas/` safely (owner review, trusted base, local tests, when not to run paid checks) | [Change CI and scripts](workflows/change-ci-and-scripts.md) |
| Understand the `skill-check` workflow, its stages, and its gate | [Skill-check pipeline](operations/skill-check-pipeline.md) |
| Understand the `app-check` and `app-build` workflows, plan review, implementation review, and the report | [App-check pipeline](operations/app-check-pipeline.md) |
| Check the local commands and which of them cost money | [Local verification](operations/local-verification.md) |
| Check budgets, timeouts, models, and size limits (costs) | [Cost and limits](operations/cost-and-limits.md) |
| Understand how the wiki is generated, refreshed, and deployed | [OpenWiki generation](operations/openwiki-generation.md) |
| Understand GitHub triggers, permissions, concurrency, artifacts, labels, and PR comments | [GitHub Actions and comments](integrations/github-actions-and-comments.md) |
| Understand how scripts call `claude -p` and which tools Claude gets | [Claude Code CLI integration](integrations/claude-code-cli.md) |
| Understand the GitHub Copilot CLI used as the second app reviewer (`openai`) | [GitHub Copilot CLI as second app reviewer](integrations/copilot-cli.md) |
| Understand Langfuse traces, generations, and the `merged` score | [Langfuse tracing](integrations/langfuse-tracing.md) |
| Work on the Rezerwo application in `app/` (overview; the detailed app wiki is separate) | [Rezerwo application](app/rezerwo-app.md) |

## Suggested reading order

1. This page, for the map of systems, entry points, and workflows.
2. [Repository overview](architecture/repository-overview.md), for the layout and owners of each area.
3. [CI scripts toolchain](architecture/ci-scripts-toolchain.md), if you will touch `scripts/`, `prompts/`, or `schemas/`.
4. Concepts: [Skill contract](concepts/skill-contract.md), [Plans and hand-off artifacts](concepts/plans-and-handoff-artifacts.md), [Verdicts, findings and metrics](concepts/verdicts-and-metrics.md).
5. [Trust boundaries](concepts/trust-boundaries.md), before you touch any workflow or script.
6. Skills: [Skill catalog](skills/skill-catalog.md), then [Planning and review skills](skills/planning-and-review-skills.md), [Helper skills](skills/helper-skills.md), and [rez-delivery](skills/rez-delivery.md).
7. Workflows: [Ticket to pull request](workflows/ticket-to-pr.md), [Change a skill](workflows/change-a-skill.md), [Change CI and scripts](workflows/change-ci-and-scripts.md).
8. Operations: [Skill-check pipeline](operations/skill-check-pipeline.md) or [App-check pipeline](operations/app-check-pipeline.md) for the CI path your change triggers, then [Local verification](operations/local-verification.md), [Cost and limits](operations/cost-and-limits.md), and [OpenWiki generation](operations/openwiki-generation.md).
9. Integrations: [GitHub Actions and comments](integrations/github-actions-and-comments.md), [Claude Code CLI integration](integrations/claude-code-cli.md), [Copilot CLI](integrations/copilot-cli.md), [Langfuse tracing](integrations/langfuse-tracing.md), and the review internals in [Skill evaluation harness](architecture/eval-harness.md) and [Review agent runtime](architecture/review-agent-runtime.md).
10. App: [Rezerwo application](app/rezerwo-app.md), last, and only if your task touches `app/`.

## Local commands

Requirements: Node.js 22 or later (`engines` in [`package.json`](../package.json)). Install dependencies once, then run the checks:

```bash
npm ci            # install script dependencies (the only dependency is yaml)
npm run lint      # lint all skills; static checks only, no network, no model
npm test          # script tests; no model, no cost
npm run test:leak # eval isolation probe; runs a model and costs money (about USD 0.2)
```

`npm run lint` runs [`scripts/lint-skill.mjs`](../scripts/lint-skill.mjs) on the skills in `plugins/rezerwo-skills/skills/`. `npm test` is also run by the `toolkit-check` workflow. `npm run test:leak` runs an eval isolation probe ([`test/leak-probe.mjs`](../test/leak-probe.mjs)) that is not part of `npm test`.

Some checks call a model and need Claude Code or `ANTHROPIC_API_KEY`. These are the security review, the eval, and the agent review. Each one has a budget, and each costs money, so run them only when needed. Commands, costs, and environment requirements are in [Local verification](operations/local-verification.md). Budget variables are listed in [Cost and limits](operations/cost-and-limits.md).

## Practice application scope (`app/`)

`app/` is the Rezerwo practice application, used for implementation exercises in the workshop. This wiki covers only how the repository, its CI, and its skills use `app/`. The application's own rules are in [`app/AGENTS.md`](../app/AGENTS.md), and its detailed generated wiki is in [`app/openwiki/`](../app/openwiki/), which is separate from this wiki. Start with the [Rezerwo application](app/rezerwo-app.md) overview.

To prepare the application on your machine, run `cd app && ./setup.sh all`, then `./check.sh all`. On Windows, use the `.ps1` scripts. `setup.sh` also copies `app/.env.example` to `app/.env` when that file is missing, and it creates the local `dev.db` and `prod.db` databases. See [`app/README.md`](../app/README.md) and [Rezerwo application](app/rezerwo-app.md).
