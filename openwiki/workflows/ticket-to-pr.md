---
type: workflow
title: From ticket to pull request
description: Step-by-step workflow for taking a Rezerwo ticket (for example REZ-101) to a pull request, either by running the rez-* skills by hand or with the rez-delivery shortcut - plan, plan review, approval, implementation, implementation review, PR description - plus the app-build and app-check CI checks on the PR, the CI labels that re-run reviews, and the Langfuse merged score written when the PR closes.
tags: [workflow, ticket, pull-request, planning, code-review, skills, rez-delivery, app-check, labels, workshop, rezerwo]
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
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-566e993351b4fc9de152907f
    resource: repo://app/AGENTS.md
  - id: openwiki-source-f99e676a5ff30c409d787cc6
    resource: repo://app/tickets/REZ-101.md
  - id: openwiki-source-d1c4b6ce804ad3297f49c1aa
    resource: repo://plugins/rezerwo-skills/skills/pr-description/SKILL.md
  - id: openwiki-source-865aac334dc4aa6cf6d70eb0
    resource: repo://plugins/rezerwo-skills/skills/rez-delivery/SKILL.md
  - id: openwiki-source-a9cc89c263bc6f8ddfcea560
    resource: repo://plugins/rezerwo-skills/skills/rez-implement/SKILL.md
  - id: openwiki-source-306a3ef85e8c3b370cab15b5
    resource: repo://plugins/rezerwo-skills/skills/rez-implementation-review/SKILL.md
  - id: openwiki-source-15224bd5803b0b73d3002f88
    resource: repo://plugins/rezerwo-skills/skills/rez-plan-review/SKILL.md
  - id: openwiki-source-8d1e523f8de9268442c35740
    resource: repo://plugins/rezerwo-skills/skills/rez-plan/SKILL.md
  - id: openwiki-source-891e0c161555dd9c5467c030
    resource: repo://prompts/agent-review-ci.md
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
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
  - id: openwiki-source-ed564a477d304253ef0915e4
    resource: repo://scripts/lib/review-models.mjs
  - id: openwiki-source-5f65992c08f424363e48d3b7
    resource: repo://scripts/lib/sandbox.mjs
  - id: openwiki-source-4ed0041efde0dbb9c8e4d560
    resource: repo://scripts/to-langfuse.mjs
generated: { by: "openwiki/0.9.0", at: "2026-12-10T11:41:11.571Z" }
---

# From ticket to pull request

This page describes the workflow a team member or a workshop student follows to move a ticket from `app/tickets/` to an open pull request, and then to a closed pull request with a Langfuse score. There are two routes to the same result:

- **Manual route**: run `rez-plan`, `rez-plan-review`, `rez-implement`, `rez-implementation-review` and `pr-description` one by one from the repository root.
- **Shortcut route**: run `/rez-delivery <ID>`, which calls the same skills in order and stops for your approval after the plan review. See [rez-delivery](../skills/rez-delivery.md).

Both routes keep the plan and the reviews as files in `.plans/`. Once the branch is pushed and a pull request to `main`, `workshop-a` or `workshop-b` is open, two GitHub Actions workflows run on it: `app-build`, which builds and tests the application, and `app-check`, which runs the agent reviews and posts one report comment. The skills themselves are described in [Planning and review skills](../skills/planning-and-review-skills.md) and [Helper skills](../skills/helper-skills.md). The README skill table lists the four `rez-*` flow skills, `rez-delivery`, and the helper skills `pr-description`, `tests-from-criteria` and `decision-record`; the last two are not part of this ticket flow. This page focuses on the order of steps, the artifacts they leave behind, and where the automated checks fit. For the artifact contract itself see [Plan and handoff artifacts](../concepts/plans-and-handoff-artifacts.md).

The workshop ticket is [`app/tickets/REZ-101.md`](../../app/tickets/REZ-101.md). This page does not copy ticket content. Read the ticket file for the requirements, and use the [Rezerwo application](../app/rezerwo-app.md) page for the application context and the current status of the ticket.

## Workshop variant

The workshop runs this flow as exercise W3 (ticket to pull request) and exercise 5 (review on CI) in the [root README](../../README.md). It differs from a team's default setup in these ways:

- Pull requests may target `main`, `workshop-a` or `workshop-b`. The PR workflows accept all three branches.
- Two reviewers run on CI. Reviewer A is Claude (the `claude` leg). Reviewer B is GitHub Copilot with an OpenAI model (the `openai` leg). The report comment shows both side by side, so participants can compare verdicts, findings, model, time and cost.
- Reviewer B needs the repository secret `COPILOT_GITHUB_TOKEN`. Without it, the `openai` leg records the verdict `skipped` with the summary `skipped: missing COPILOT_GITHUB_TOKEN`, and the report shows that result instead of a review.
- To compare another model on the same PR, participants add a `model:*` label. The label rules are in [CI labels that re-run reviews](#ci-labels-that-re-run-reviews).

## Overview

```mermaid
sequenceDiagram
    actor Dev as Developer
    participant RP as rez-plan
    participant PL as .plans folder
    participant PRV as rez-plan-review
    participant RI as rez-implement
    participant CT as Code and tests
    participant IR as rez-implementation-review
    participant PD as pr-description
    participant PRX as Pull request
    participant AB as app-build
    participant AC as app-check
    participant LF as Langfuse
    Dev->>RP: run rez-plan for the ticket
    RP->>PL: write ticket plan file
    Dev->>PRV: run rez-plan-review
    PRV->>PL: read plan and ticket
    PRV->>PL: write review file with verdict
    alt verdict is changes needed
        Dev->>RP: fix plan then review again
    else verdict is ready
        Note over Dev,PRV: human stop - the developer approves the plan
        Dev->>RI: approve and run rez-implement
    end
    RI->>PL: read plan steps in order
    RI->>CT: edit files and write planned tests
    Dev->>IR: run rez-implementation-review
    IR->>CT: read diff against main
    IR->>PL: write implementation review file
    Dev->>PD: ask for PR description
    PD->>CT: read git diff main...HEAD
    PD-->>Dev: title and four sections
    Dev->>PRX: open pull request with .plans files
    PRX->>AB: pull_request event for app changes
    AB->>CT: setup.sh all then check.sh all
    PRX->>AC: pull_request_target event for app or plans changes
    AC->>PL: agent plan review of changed plan files
    AC->>CT: agent implementation review of PR diff when app changed
    AC-->>PRX: one report comment with verdicts and cost
    AC->>LF: one trace per run with model calls
    Dev->>PRX: push a changed plan
    PRX->>AC: synchronize event runs the plan review again
    Dev->>PRX: add or remove a model label
    PRX->>AC: labeled or unlabeled event runs the reviews again
    Dev->>PRX: merge or close
    PRX->>LF: closed event adds merged score
```

Caption: the developer drives five local steps (plan, plan review, implement, implementation review, PR description). The human stop sits between a ready plan review and implementation; with `rez-delivery` the skill stops there and waits for the answer. The pull request then triggers `app-build` and `app-check`, whose agent reviews and report are advisory and do not gate the merge. A changed plan or a label change runs the reviews again on the PR. Closing the PR writes the `merged` score to the Langfuse traces.

## Step 1: Plan the ticket (`rez-plan`)

Start in the repository root and run `claude` there, then ask for a plan, for example "zaplanuj ticket REZ-101" or "plan REZ-101". The skill is described in [`rez-plan/SKILL.md`](../../plugins/rezerwo-skills/skills/rez-plan/SKILL.md).

The skill finds the ticket with a Glob for `**/<ID>.md`, reads the whole ticket, reads `AGENTS.md` or `README.md` of the touched directory, and reads every code location it names before putting it in the plan. It writes `.plans/<ID>.md` in English, with these sections in this order: `Scope`, `Files to change`, `Steps`, `Tests`, and `Risks`. The plan is limited to at most 10 steps, each of which is a check-able change that leaves the code building, and it names real files and functions. An existing plan file is overwritten.

The plan must map every acceptance criterion in the ticket to at least one step and one test; the plan review checks that mapping. The plan has to name the code that the ticket touches as found by reading the code under `app/`. The page does not prescribe those file or function names; the plan must take them from the code.

## Step 2: Review the plan (`rez-plan-review`)

Run `rez-plan-review` on the same ticket. The skill reads `.plans/<ID>.md`, reads the ticket outside `.plans/`, checks in the code that the named files and functions exist, and walks a checklist: all sections present, sensible step order, scope matching the ticket, every acceptance criterion mapped to at least one step and one test, tests present, and risks listed. Findings carry one of three severities: `critical` (wrong behavior or cannot be carried out), `major` (must be fixed before implementation), and `minor` (does not block).

The result is saved to `.plans/<ID>-review.md` with a `Verdict: ready | changes needed` line. The verdict is `changes needed` when there is at least one `critical` or `major` finding. This is the only point in the local flow where the workflow forces a return to planning: fix `.plans/<ID>.md`, then review again. A plan that is `ready` (or has only `minor` findings) can move on to the approval point and then to implementation.

## Step 3: Approve and implement the plan (`rez-implement`)

Approval is a human decision. In the manual route it is implicit: you decide to run `rez-implement`. In the `rez-delivery` route the skill stops after the plan review and asks for it explicitly (see the shortcut section below).

Run `rez-implement` with the plan. The skill reads `.plans/<ID>.md`, reads the ticket, reads `AGENTS.md` in the directory it works in (for `app/` changes that is `app/AGENTS.md`, which asks for the domain rules in `context/foundation/` and for `setup.sh` and `check.sh` when the tools are available), and then carries out the steps in order. It reads each file before changing it and writes the tests listed in the plan's `Tests` section in the style of the existing tests.

The skill's rules are: change only the files the plan needs, do not change existing tests unless the plan requires it, and do not add dependencies. Its allowed tools include `Bash(dotnet test:*)` and `Bash(npm test:*)`, so tests can be run during implementation. At the end it lists the changed files with one sentence each. The source of this behavior is [`rez-implement/SKILL.md`](../../plugins/rezerwo-skills/skills/rez-implement/SKILL.md).

Run the narrowest check that proves the change first (for the API, `dotnet test` on the relevant project). Before opening the pull request, run the same scripts that CI runs, described in Step 6.

## Step 4: Review the implementation (`rez-implementation-review`)

In the manual route, run `rez-implementation-review` after the code is committed on the feature branch. The skill takes the diff from a file if one is named (for example `changes.diff`), or asks for the output of `git diff main...HEAD`. It also reads `.plans/<ID>.md` and the ticket. It looks at readability, duplication, consistency with the surrounding code, whether comments explain "why", whether tests exist, and error handling.

The output is `.plans/<ID>-impl-review.md` with a verdict of `approve`, `changes needed`, or `reject`, and findings in the form ``[critical|major|minor] `file:line` – problem and suggested fix``. The skill defines `major` as "must be fixed before merge", so treat `critical` and `major` findings as blocking. Fix the code, rerun the review if needed, and keep the final review file in the branch.

The `rez-delivery` route runs this review earlier, on uncommitted changes; see the shortcut section.

## Step 5: Write the PR description (`pr-description`)

Ask for the description when the branch is ready, for example "opis PR-a". The skill is written in Polish and is defined in [`pr-description/SKILL.md`](../../plugins/rezerwo-skills/skills/pr-description/SKILL.md). It reads the diff, uses `git diff main...HEAD` or a named diff file, and reads surrounding code only when the diff does not explain a changed function. It describes only what is in the diff and writes "Powód: do uzupełnienia przez autora" when the reason is not visible in code or comments.

The format is fixed:

- a first line `[obszar] Tytuł`, an imperative title of at most 72 characters, where the area is the module or directory that most changes belong to;
- `## Co się zmienia` with one item per behavior change, including concrete before and after values;
- `## Dlaczego` with one to three sentences;
- `## Jak sprawdzić` with checkboxes `- [ ]` that a reviewer can run without guessing;
- `## Ryzyka`, which must consider existing records, API clients, and user communication, or state "Brak zidentyfikowanych ryzyk" with a reason.

The description is limited to 2500 characters. The skill's output is only the description itself, so it can be pasted into the PR body.

## Step 6: Open the pull request and let CI check it

Push the branch and open a pull request to `main`, `workshop-a` or `workshop-b`. Commit the plan and review files in `.plans/` with the PR, because the workshop rules say that plans and reviews are part of the pull request. Keep commit messages short and in English, as the root `AGENTS.md` asks. Nothing in the skills commits, pushes or opens the PR; those steps are yours.

Two workflows react to the PR. They are separate, and only `app-check` posts the report comment.

- **`app-build`** ([`app-build.yml`](../../.github/workflows/app-build.yml)) runs on `pull_request` events (`opened`, `synchronize`, `reopened`) to those three branches that touch `app/**`. On an Ubuntu runner with .NET `10.x` and Node 22 it runs `bash app/setup.sh all` and then `bash app/check.sh all`. Its permissions are read-only and it passes no secrets, because it executes code from the PR. It has no fork condition, so it also runs for fork PRs. It has no `labeled` trigger. The application's own setup and checks are described in [Rezerwo application](../app/rezerwo-app.md).
- **`app-check`** ([`app-check.yml`](../../.github/workflows/app-check.yml)) runs on `pull_request_target` events of the same three types plus `labeled` and `unlabeled`, for PRs to the same branches that touch `app/**` or `.plans/**`. Its jobs are:
  - `detect` checks out the PR head and diffs `base...head`. It sets two outputs: `app` is `true` when a file under `app/` changed, and `kinds` is a list that contains `plan` when any top-level `.plans/<name>.md` changed and `impl` when `app` is `true`. It is skipped only for a same-repository PR whose head branch is `openwiki/update`.
  - `review` is a matrix of each kind and each reviewer, `claude` and `openai`, with `fail-fast` disabled. For `plan`, [`agent-review.mjs`](../../scripts/agent-review.mjs) reviews each plan whose name looks like a ticket ID (`.plans/REZ-101.md`, `.plans/T-201.md`, `.plans/Z01.md`). Other top-level `.plans` files, such as `README.md` or `REZ-101-review.md`, start the leg but produce no model call. For `impl`, it reviews the whole base-to-head PR diff, including `.plans/` files, against the plan and the ticket. A PR that changes only plans therefore gets no implementation review.
  - `report` runs after `review` whatever the result of the matrix legs. It waits for the `app-build` conclusion of the same head SHA through the GitHub API (up to 125 polls about 10 seconds apart; if no conclusion arrives it reports `unavailable`), then posts or updates one PR comment, uploads `metrics.json` as an artifact kept for 30 days, and sends it to Langfuse.

Both workflows have a concurrency group per PR number with `cancel-in-progress`, so a new run for the same PR cancels the older one. A new commit and a label change both start a new run.

The agent reviews in CI are read-only. The `claude` leg runs `claude -p --bare` with only `Read`, `Grep` and `Glob`, in a copy of the PR checkout from which `.claude`, `.github`, `.mcp.json` and `.env` files are removed, with a deny-rule settings file. The `openai` leg runs the GitHub Copilot CLI with the `view`, `grep` and `glob` tools and denies shell, write and URL access. Both legs take the skill and the review prompt from the base commit, treat the PR files as data, and return JSON that matches a schema instead of writing a review file. The verdicts therefore appear in the PR comment and in the `<kind>-<reviewer>-review` artifacts, not as new files in `.plans/`. The trust model is described in [Trust boundaries](../concepts/trust-boundaries.md).

The report comment is the place to read the outcome. It lists the build result, and for each review its verdict, model, cost and duration, followed by every finding with its severity, location and issue text. Only the counts go into `metrics.json`, so finding text does not reach the metrics artifact or Langfuse.

Nothing in these workflows blocks merge by itself: neither workflow defines a required gate job. A developer should treat a failed `app-build` as a stop sign and read the review comment before asking for a human review.

Fork PRs need one caveat. The review and report jobs of `app-check` have no same-repository condition. Under `pull_request_target` they receive `ANTHROPIC_API_KEY` (the `claude` leg), `COPILOT_GITHUB_TOKEN` (the `openai` leg) and the Langfuse keys (the report job). A fork PR that touches `app/` or `.plans/` therefore also gets agent reviews and the report comment. Treat changes to these conditions as a trust-boundary change.

## After a plan changes

A plan can change after its review. The two copies of the review behave differently.

- **Locally**, `.plans/<ID>-review.md` is a snapshot. Editing `.plans/<ID>.md` does not update it. Run `rez-plan-review` again so that the review file matches the plan. In the `rez-delivery` route the skill does this when you ask for changes at the checkpoint.
- **In CI**, nothing is stored between runs. `detect` computes `kinds` from the whole `base...head` diff, not from the latest push, and `.plans/**` is in the workflow's path filter. A push that changes `.plans/<ID>.md` therefore starts `app-check`, and the plan review runs again on the current file. While the PR still contains a top-level plan file, every later `app-check` run repeats the plan review too, including a push that touched only `app/`. CI writes its result only to the PR comment; it does not create or update `.plans/<ID>-review.md`.

Approval is not recorded by CI. A plan that changes after you approved it is not approved again automatically. Rerun `rez-plan-review` and make the approval decision again before you continue with the implementation.

## CI labels that re-run reviews

Labels on the pull request affect app-check in two ways.

- **Model choice.** For the `claude` leg, `model:haiku`, `model:sonnet` and `model:opus` select the Claude model. For the `openai` leg, `model:gpt-5.3-codex` and `model:gpt-5.4` select the Copilot model. The mapping is in [`review-models.mjs`](../../scripts/lib/review-models.mjs). A reviewer uses a label only when exactly one distinct model is selected for it; otherwise it uses its configured default (`REVIEW_MODEL` for Claude, `REVIEW_MODEL_2` for Copilot). Labels for the other reviewer are ignored. Keep one model label per reviewer.
- **Re-running.** Adding or removing any label fires the `labeled` or `unlabeled` event of `app-check`, so both review legs run again with the current labels. The path filter still applies: a label change on a PR that touches neither `app/**` nor `.plans/**` starts nothing. Labels do not change which reviews run, and they do not trigger `app-build` or `skill-check`, which have no label trigger.

The report shows the model used for each reviewer, so a label change is visible in the comment.

## Where the artifacts live

| Artifact | Created by | Location | Part of the PR |
|---|---|---|---|
| Ticket (Polish) | Already in the repository | `app/tickets/<ID>.md` | Input to the flow, not a flow output |
| Plan | `rez-plan` (or `rez-delivery`) | `.plans/<ID>.md` | Yes |
| Plan review | `rez-plan-review` (or `rez-delivery`) | `.plans/<ID>-review.md` | Yes |
| Implementation | `rez-implement` | application files under `app/`, tests | Yes |
| Implementation review | `rez-implementation-review` (or `rez-delivery`) | `.plans/<ID>-impl-review.md` | Yes |
| PR description | `pr-description` | PR body (text output) | No, pasted in |
| CI review verdicts | `app-check` review legs | PR comment, `plan-claude-review`, `plan-openai-review`, `impl-claude-review` and `impl-openai-review` artifacts (7 days) | No |
| CI metrics | `app-check` report | `metrics` artifact (30 days) | No |
| Langfuse traces and `merged` score | `app-check`, `skill-check`, `langfuse-pr-closed` | Langfuse | No |

Keep the ticket file in its original language. Plans and reviews are in English, as the root `AGENTS.md` and `app/AGENTS.md` require. The ticket identifier in the plan and review file names must match the ticket file name, because `agent-review.mjs` uses the same identifier to locate the ticket.

## How CI finds the ticket

The two agent reviews find the ticket in different ways, and both report the result in the comment.

- **Plan review** uses the ID from the plan file name. Only ticket-shaped names are reviewed, so `.plans/REZ-101.md` gives `REZ-101`.
- **Implementation review** takes the ID from the first changed ticket-shaped plan file, then from the head branch name, then from the PR title. The pattern matches identifiers such as `REZ-101` or `Z01`.

The script then searches the PR copy for `<ID>.md`, skipping `.plans/`. If it finds no ticket file, the review still runs without the ticket, and the report marks the review with "nie znaleziono ticketu".

This means the branch name and PR title should contain the ticket identifier. A missing identifier does not stop the review, but it weakens the check that each acceptance criterion has a step and a test.

## Failure modes and checks

- **Acceptance criterion without a step or test.** The `rez-plan-review` checklist asks for this mapping; a missing mapping is a finding to fix before implementing.
- **Implementation diverges from the plan.** `rez-implementation-review` reads the diff together with `.plans/<ID>.md` and the ticket; the skill's rules ask `rez-implement` itself to change only files the plan needs.
- **Plan changed after review.** The local review file is stale until you rerun `rez-plan-review`. CI reruns the plan review on the current file and does not record approval; see [After a plan changes](#after-a-plan-changes).
- **Build fails in CI.** `app-build` fails and the report shows the build as failed. Because CI pins .NET `10.x` and Node 22, a local environment with other versions can pass or fail differently from CI.
- **Build result not available.** If `app-build` has no conclusion after the report's polling window, the comment shows the build as unavailable. Check the `app-build` run directly.
- **Review returns no verdict.** The CI script records `error` as the verdict and includes the run subtype in the summary; the report still posts.
- **Review script fails before writing its result.** The review artifact is uploaded with `if-no-files-found: ignore`, so the comment silently omits that review. Check the Actions job status when a review section is missing.
- **Very large diff.** The CI script truncates the diff at 150,000 characters and tells the reviewer in the prompt that only the visible part is available.
- **Ticket file not found.** The review continues without the ticket and the comment says the ticket was not found.
- **Plan-only PR.** Only the `plan` kind runs; there is no implementation review for a PR that changes no `app/` file.
- **Copilot secret missing.** The `openai` leg records `skipped` and the comment shows the skip reason. This is expected in a workshop repository that has not added `COPILOT_GITHUB_TOKEN`.
- **Budget limit.** The Claude review has a budget of `REVIEW_BUDGET_USD` (default 0.5 USD). The Copilot review has `REVIEW_COPILOT_MAX_CREDITS` (default 1 AI credit). Each leg has a 10-minute timeout. Costs are reported per review in the comment and in the metrics.
- **Fork PR.** Agent reviews and the report run for fork PRs that touch `app/` or `.plans/` as well; see the caveat in Step 6.

## Workshop checklist

1. Read [`app/tickets/REZ-101.md`](../../app/tickets/REZ-101.md), or an archived ticket from `app/archive/prior-tickets/` if you finish early.
2. Prepare the application: `cd app` and run `./setup.sh all` (Windows: `./setup.ps1 all`).
3. From the repository root, run `rez-plan`, then `rez-plan-review`, and repeat until the verdict is `ready`. Alternatively run `/rez-delivery REZ-101` and answer the approval question.
4. Run `rez-implement`, then run the narrow test for the change.
5. Run `rez-implementation-review` and fix `critical` and `major` findings.
6. Keep `.plans/<ID>.md` consistent with what was implemented before the PR is opened.
7. Run `pr-description` and paste the result into the PR body.
8. Open the PR, wait for `app-build` and `app-check`, and read the report comment before asking for review. To compare models, add a `model:*` label and wait for the reviews to run again. Reviewer B needs `COPILOT_GITHUB_TOKEN` to run.

## Shortcut: `rez-delivery`

[`rez-delivery`](../skills/rez-delivery.md) runs the local flow for one ticket in a single conversation. Start it from the repository root with `/rez-delivery REZ-101` or with an equivalent request such as "deliver REZ-101". It reads its own starting point from `.plans/`:

- no `.plans/<ID>.md` yet: it starts with `rez-plan`;
- the plan exists but is not approved: it starts with `rez-plan-review`;
- the plan exists and you say it is approved: it starts with `rez-implement`.

The sequence is: plan, plan review, then a checkpoint. At the checkpoint the skill shows the plan path, a two-sentence summary, the review verdict with finding counts, and the question "Approve the plan and start the implementation?", and it does not continue in that turn. If you ask for changes, it updates the plan, reruns the plan review and returns to the checkpoint. After approval it runs `rez-implement`, then collects the changes.

Collecting the changes means running `git diff` and `git status --short` and reading every new untracked file in full. `rez-implementation-review` then runs on those uncommitted changes, which is why this route does not need a commit before the review. Its verdict is written to `.plans/<ID>-impl-review.md`. The last step is `pr-description`, whose output the skill shows to you.

Two boundaries apply. Git is read-only in this flow: committing, pushing, switching branches and opening the pull request remain your work. The skill's own allowed tools do not include `app/setup.sh` or `app/check.sh`, so run those yourself before pushing. The skill finishes with a list of files created or changed in each step and the verdicts of both reviews.

Because the local implementation review reads uncommitted changes and the CI review reads the committed PR diff from `base...head`, the two reviews can disagree; the CI comment is the one that matters for the merge discussion.

## How the merged score is written

When the PR is closed, whether merged or not, [`langfuse-pr-closed.yml`](../../.github/workflows/langfuse-pr-closed.yml) runs on `pull_request_target` `closed` events for PRs to `main`, `workshop-a` or `workshop-b`. It checks out the base SHA and runs that branch's `scripts/to-langfuse.mjs --pr-closed` with the PR number, the head branch name and the merged flag. The script finds the `skill-check` and `app-check` runs whose display title matches the PR number and whose branch matches the PR head, recomputes the trace id for each run attempt, and writes a `merged` score of `1` for a merged PR or `0` otherwise to each trace. The score id is derived from the trace, so closing the PR again overwrites the score instead of adding another. Without Langfuse keys nothing is sent, and a send error becomes a workflow warning instead of a failure. The metrics this score sits next to are described in [Verdicts and metrics](../concepts/verdicts-and-metrics.md), and the trace layout in [Langfuse tracing](../integrations/langfuse-tracing.md).
