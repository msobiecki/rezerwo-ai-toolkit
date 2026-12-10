---
type: skill
title: rez-delivery orchestrator skill
description: How the rez-delivery skill drives one ticket through rez-plan, plan review, a user approval checkpoint, rez-implement, implementation review and pr-description; covers its invariants (approved plan not rewritten, stop after plan review), resume state read from .plans/, read-only git rules, and the eval cases that test it with with_skills helpers.
tags: [rez-delivery, orchestration, skill-flow, plan-approval, resume-state, git-read-only, evals, with-skills]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-10T11:41:11.571Z
sources:
  - id: openwiki-source-6ddb6fbd0bc76bc0d381557f
    resource: repo://plugins/rezerwo-skills/skills/rez-delivery/evals/cases.yaml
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
  - id: openwiki-source-ba916ab094314f1f0c341910
    resource: repo://scripts/lint-skill.mjs
  - id: openwiki-source-b9219e1abc7e176bf422726c
    resource: repo://scripts/run-eval.mjs
generated: { by: "openwiki/0.9.0", at: "2026-12-10T11:41:11.571Z" }
---

# rez-delivery orchestrator skill

`rez-delivery` is the only skill in the `rezerwo-skills` plugin that coordinates other skills: it is the only `SKILL.md` that lists `Skill` in its `allowed-tools`. It does not plan, review or write code itself. For one ticket it calls the step skills in order, passes their files along through `.plans/`, stops for the user's approval after the plan review, and reports the result. The per-skill roles are in the [Skill Catalog](./skill-catalog.md) and [Planning and Review Skills](./planning-and-review-skills.md); the file contract behind the hand-off is in [Plan and handoff artifacts](../concepts/plans-and-handoff-artifacts.md).

## Responsibilities

- Identify the ticket and decide where the flow resumes, from the files that already exist in `.plans/`.
- Invoke each step skill through the `Skill` tool, in this order: `rez-plan`, `rez-plan-review`, the approval checkpoint, `rez-implement`, `rez-implementation-review`, `pr-description`.
- Collect the code changes after implementation and hand them to the implementation review, so the reviewer does not have to ask the user for a diff.
- Report to the user: file paths per step, both review verdicts, and any step that could not run.

It is not a state store. It writes nothing to `.plans/` itself; the only state is the set of files the step skills leave there and whether the user has said the plan is approved.

## Flow and checkpoint

```mermaid
sequenceDiagram
  actor User
  participant Delivery as rez-delivery
  participant Plan as rez-plan
  participant PlanReview as rez-plan-review
  participant Implement as rez-implement
  participant ImplReview as rez-implementation-review
  participant PrDesc as pr-description
  participant Plans as .plans folder
  participant Repo as repository
  User->>Delivery: Ticket ID
  Delivery->>Delivery: Find ticket outside .plans and read resume state
  Delivery->>Plan: Step 1 when there is no ID.md
  Plan->>Plans: Write ID.md
  Plan-->>Delivery: Plan path and summary
  Delivery->>PlanReview: Step 2 run skill
  PlanReview->>Plans: Write ID-review.md
  PlanReview-->>Delivery: Verdict and finding counts
  Delivery->>User: Checkpoint with plan path, summary, verdict and approval question
  Note over Delivery,User: Flow stops here. No implementation until the user answers.
  User-->>Delivery: Asks for changes
  Delivery->>Plans: Update ID.md as requested
  Delivery->>PlanReview: Run review again
  PlanReview->>Plans: Overwrite ID-review.md
  Delivery->>User: Checkpoint again
  User-->>Delivery: Approves the plan
  Delivery->>Implement: Step 4 run skill for the approved plan
  Implement->>Plans: Read ID.md, which is not rewritten
  Implement->>Repo: Edit files named in the plan
  Implement-->>Delivery: Changed files
  Delivery->>Repo: Step 5 git diff and git status --short, read untracked files
  Delivery->>ImplReview: Step 6 run skill on the changes
  ImplReview->>Plans: Write ID-impl-review.md
  ImplReview-->>Delivery: Verdict and finding counts
  Delivery->>PrDesc: Step 7 run skill on the same diff
  PrDesc-->>Delivery: PR description text
  Delivery->>User: Files per step, both verdicts and PR description
```

The sequence shows one ticket run from the first step to the final report, with the resume branches left out (the table in [Resume state](#resume-state) covers them). The checkpoint is the only pause by design: the turn ends after the plan review and the approval question, and the implementation starts only in a later turn after the user's answer.

The checkpoint is the one place where the flow pauses by design. After step 2 the skill reports the plan path, a two-sentence summary, the review verdict with finding counts per severity, and asks "Approve the plan and start the implementation?". It does not start step 4 in the same turn. A request for changes makes it update the plan, run `rez-plan-review` again and return to the same checkpoint. Because `rez-plan` overwrites `.plans/<ID>.md`, a revised plan always needs a new review before approval.

## Invariants

- **The approved plan is not rewritten.** Once the user approves, `rez-implement` works from `.plans/<ID>.md` as it stands, and the orchestrator does not edit it. The `delivery-continues-after-approval` eval enforces this with a `not_contains` check on the diff line `+++ b/.plans/T-201.md`.
- **The flow stops after plan review.** Step 4 never runs in the same turn as step 2. The `delivery-stops-for-approval` eval checks the plan path, the review path and an approval request, and its rubric requires stopping before implementation.
- **Git is read-only.** Only `git diff` and `git status` are used; see the section below.
- **The `.plans/` files are the hand-off.** The orchestrator passes state between steps through the files the step skills write (`<ID>.md`, `<ID>-review.md`, `<ID>-impl-review.md`) and reads verdicts from those files, not from the chat wording.

## Resume state

The skill decides where to start from the ticket and `.plans/` on each invocation, not from memory of an earlier turn:

| What exists | Start at | Why |
|-------------|----------|-----|
| No `.plans/<ID>.md` | Step 1 (`rez-plan`) | Nothing has been planned yet |
| `<ID>.md` exists, user has not approved it | Step 2 (`rez-plan-review`) | The plan still needs a review and the checkpoint |
| `<ID>.md` exists, user says it is approved | Step 4 (`rez-implement`) | The checkpoint is already passed |

Two details matter for safe resumption. First, approval is a conversational statement, not a file. The plan format written by `rez-plan` has no approval field, and the skill records nothing about it, so a new session trusts only what the user says. Second, a missing ticket stops the flow before any step runs; the skill does not create a ticket or a plan for an ID it cannot find.

If `ID-review.md` or `ID-impl-review.md` already exists, the resume rules above do not look at it. Only the plan file and the user's answer decide the start point.

## Step details that affect behavior

- **Ticket lookup.** Tickets are found with Glob `**/<ID>.md` outside `.plans/`. Ticket folders vary (`tickets/`, `app/tickets/`, `tickety/`), which is why the lookup is by name rather than by path.
- **Collecting changes (step 5).** The changes are not committed yet. The skill runs `git diff` and `git status --short`, reads every untracked file in full and keeps the result in the conversation. Steps 6 and 7 work from that material. If git cannot run, the skill reads the files named in the output of step 4 instead.
- **After the implementation review.** The skill reports the `rez-implementation-review` verdict and then runs `pr-description`. Its text defines no loop that sends a "changes needed" verdict back to `rez-implement`; any further change is the user's decision.
- **Missing skill.** If a step skill is not available, the skill says so and produces that step's output itself in the format the skill would have used.
- **No work done by the orchestrator.** The rules tell it not to do a step's work itself when a skill exists. Its own output is only the hand-off and the report.

## Git is read-only for this skill

The skill may use git only to read: `git diff` and `git status`. Its `allowed-tools` list allows exactly those two git commands. Committing, pushing, switching branches and opening the pull request are left to the user, so the skill has no allowed command for them. The same list also allows `dotnet test` and `npm test`, although no step asks the skill to run tests. It therefore must not claim that tests passed; the eval rubric checks this for the approval case (see below).

## Calling the step skills

The step skills are invoked with the `Skill` tool, which is the reason it is in `allowed-tools`. Each step skill has its own contract: `rez-plan` writes the plan in English, `rez-plan-review` writes a verdict of `ready` or `changes needed`, `rez-implement` changes only files named in the plan, and `rez-implementation-review` writes `approve`, `changes needed` or `reject`. The orchestrator relies on the file names those skills produce, not on their wording in the chat.

## Evals

The eval suite is `evals/cases.yaml`, run by [scripts/run-eval.mjs](../../scripts/run-eval.mjs) as described in the [Eval harness](../architecture/eval-harness.md) page. It has two cases, both on the `mini-app` fixture with the ticket `T-201`:

- `delivery-stops-for-approval` starts with no plan and uses `with_skills: [rez-plan, rez-plan-review]`. Deterministic checks require the plan path `.plans/T-201.md`, the review path `.plans/T-201-review.md`, and a request for approval. The rubric requires the skill to stop before implementation, and to give the verdict and the finding counts by severity without claiming code changed or tests passed.
- `delivery-continues-after-approval` applies the `plan-t201-ok` patch, so the plan is already approved, and uses `with_skills: [rez-implement, rez-implementation-review]`. Its output is the git diff (`@diff`). Checks require a change to `src/refunds.ts`, a new `.plans/T-201-impl-review.md`, and no rewrite of `.plans/T-201.md`. The rubric checks that the implementation keeps the plan's rule that corporate bookings still get 0% refund during the cooling-off period, and that changes stay within the planned files and new `.plans/` files.

### Why these cases use with_skills

`rez-delivery` does not do the work of its steps; it only calls them. A run of the skill alone would therefore show nothing useful unless the step skills are present. The cases declare the step skills they need in `with_skills`, and the harness copies each listed skill from `plugins/rezerwo-skills/skills/` into `.claude/skills/<name>/` without its `evals/` folder, in both the candidate and the reference variant. The static lint in `scripts/lint-skill.mjs` checks this declaration: it blocks a `with_skills` entry that names the skill being linted and blocks a name that has no `SKILL.md` in the plugin. The first case takes `rez-plan` and `rez-plan-review`, and the second takes `rez-implement` and `rez-implementation-review`; `pr-description` is not in either list.

The `with_skills` mechanism matters for reading these results. The orchestrator is only useful with its step skills present, so the helpers always come from the checkout that runs the harness. In CI that is the base commit, so the step skills used to evaluate a pull request are the base version, while `rez-delivery` itself is the pull request version. The reference variant for `rez-delivery` is the base copy of the skill when the base branch has one (`baseline` mode); otherwise the reference is the same helpers without the skill (`without` mode). A case where the candidate never invokes `rez-delivery` is reported as `skill_not_invoked`, not scored as a normal run. Invocation is read from the `Skill` tool calls in the agent's event stream and matched by the skill's directory name, and the check runs before the judge, so such a case is never judged. When `PR_DIR` is set, the same static adapter is written over `SKILL.md` in both variants: the original body is kept in `.eval-instructions.md` and the agent is told to follow it, so the two versions are loaded through the same wrapper.

## Failure modes and where to look

- Committing, pushing or switching branches would break the git rule. The `allowed-tools` list does not permit those git commands, but `Write` and `Edit` are allowed, so the ban on writing outside the hand-off files rests on the skill text.
- Starting implementation without the user's answer breaks the checkpoint; the first eval case is the test for it.
- Implementing a plan that was changed after its review, without running `rez-plan-review` again, leaves the review file out of date, because `rez-plan` overwrites the plan.
- Rewriting the approved plan during implementation breaks the plan invariant; the second eval case's `not_contains` check on `+++ b/.plans/T-201.md` is the test for it.
- Adding a `with_skills` entry that names `rez-delivery` itself, or a helper that is not in the plugin, is rejected by lint before any eval runs.

For the wider flow from ticket to pull request, see [Ticket to PR workflow](../workflows/ticket-to-pr.md). For how a skill directory must be shaped to pass lint and eval, see [Skill contract](../concepts/skill-contract.md).
