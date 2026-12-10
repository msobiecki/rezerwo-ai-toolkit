---
type: concept
title: Plans and hand-off artifacts in .plans
description: Explains the .plans/ convention (<TICKET>.md, <TICKET>-review.md, <TICKET>-impl-review.md) that passes work between the rez-* skills and the app-check CI reviews, including the plan-name regex CI uses, the ticket-ID fallbacks, the English-plan and Polish-ticket rule, and the ISSUE-10 commit-message plan that is present in the repository but not shipped as a skill.
tags: [plans, handoff, rez-skills, app-check, naming, conventions, ci, issue-10]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-10T11:41:11.571Z
sources:
  - id: openwiki-source-a93685e987641a3295111897
    resource: repo://.github/workflows/app-check.yml
  - id: openwiki-source-e9ef02663ec5917fabd6863e
    resource: repo://.plans/ISSUE-10.md
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-566e993351b4fc9de152907f
    resource: repo://app/AGENTS.md
  - id: openwiki-source-865aac334dc4aa6cf6d70eb0
    resource: repo://plugins/rezerwo-skills/skills/rez-delivery/SKILL.md
  - id: openwiki-source-306a3ef85e8c3b370cab15b5
    resource: repo://plugins/rezerwo-skills/skills/rez-implementation-review/SKILL.md
  - id: openwiki-source-15224bd5803b0b73d3002f88
    resource: repo://plugins/rezerwo-skills/skills/rez-plan-review/SKILL.md
  - id: openwiki-source-8d1e523f8de9268442c35740
    resource: repo://plugins/rezerwo-skills/skills/rez-plan/SKILL.md
  - id: openwiki-source-891e0c161555dd9c5467c030
    resource: repo://prompts/agent-review-ci.md
  - id: openwiki-source-dc1e0c2496af73906d0b3e46
    resource: repo://scripts/agent-review.mjs
  - id: openwiki-source-17d9a76366a5488b12305668
    resource: repo://test/ci-scripts.test.mjs
generated: { by: "openwiki/0.9.0", at: "2026-12-10T11:41:11.571Z" }
---

# Plans and hand-off artifacts in .plans/

The `.plans/` directory at the repository root holds the files that carry a ticket from one step to the next. A plan written by `rez-plan` is the input to `rez-plan-review` and `rez-implement`; the review files are the outputs of the review skills. The same file names are what the CI review script looks for when it runs on a pull request. Nothing else in the flow passes state between steps, so the names and the content of these files are a contract.

The directory is tracked by `.plans/.gitkeep`. Its only other content is `.plans/ISSUE-10.md`, a plan for a commit-message skill that is not shipped (see [ISSUE-10 plan](#issue-10-plan-present-but-not-shipped)). Each ticket produces up to three files.

## File set and naming

| File | Written by | Purpose | Overwritten |
|------|-----------|---------|-------------|
| `.plans/<ID>.md` | `rez-plan` (locally, or by a user) | The plan: scope, files to change, steps, tests, risks | Yes, `rez-plan` overwrites an existing file |
| `.plans/<ID>-review.md` | `rez-plan-review` | Plan review: verdict and findings with severity | Saved by the skill; no CI writer |
| `.plans/<ID>-impl-review.md` | `rez-implementation-review` | Implementation review: verdict and findings | Saved by the skill; no CI writer |

`<ID>` is the ticket identifier, such as `REZ-101` or `T-201`. The ticket itself is not in `.plans/`; it lives in a ticket folder such as `app/tickets/`, which is found with `**/<ID>.md` outside `.plans/`.

### Plan-file regex and ID fallbacks

The CI script uses two different patterns, and they do not accept the same IDs:

- **Plan files.** `PLAN_RE` in `scripts/agent-review.mjs` is `^\.plans/([A-Za-z]{1,6}-?\d{1,5})\.md$`. It accepts one to six letters, an optional dash and one to five digits, so `REZ-101`, `T-201` and `Z01` qualify. Names with a suffix such as `REZ-101-review.md` do not match, and neither does `README.md`.
- **Ticket IDs for the implementation review.** `TICKET_RE` is `\b([A-Z]{2,6}-\d{1,5}|Z\d{2})\b`, matched case-insensitively. The ID comes from the first changed plan file that matches `PLAN_RE`; if none does, from the head branch name (`HEAD_REF`); and if that does not match, from the pull request title (`PR_TITLE`). The result is upper-cased. Because `TICKET_RE` needs two to six letters, a one-letter key such as `T-201` is recognised only from a plan file name, not from a branch name or a title.

The review files are never inputs to the review steps. `rez-plan-review` reads only the plan and the ticket, and the CI script skips `-review` and `-impl-review` files when it looks for plans to review.

## Language

- Files in `.plans/` are written in English. The rez-* skills say so in their instructions (for example, `rez-plan` asks for the plan in English "even if the ticket is in Polish"), and the root [AGENTS.md](../../AGENTS.md) repeats the rule.
- Tickets stay in Polish. `app/AGENTS.md` says the same for `tickets/` inside `app/`, and the ticket files in `app/tickets/` are the source of the acceptance criteria that the plan must cover.
- Code identifiers, paths and commands keep their original form in all of these files.

The language rule is about the artifacts only. The conversation with the user follows the user's language, as the `rez-delivery` instructions state.

## Who reads and writes each file

```mermaid
flowchart LR
  T["Ticket in app/tickets/ (Polish)"] --> P["rez-plan writes .plans/ID.md"]
  P --> R["rez-plan-review reads plan and ticket, writes ID-review.md"]
  R --> A{"User approves plan"}
  A -->|yes| I["rez-implement reads plan, writes code and tests"]
  I --> IR["rez-implementation-review reads diff, plan and ticket, writes ID-impl-review.md"]
  P -.-> CP["app-check plan-review reads PR copy of ID.md, writes JSON artifact only"]
  IR -.-> CI["app-check impl-review reads PR diff and plan, writes JSON artifact only"]
```

Caption: the solid path is the local skill chain managed by `rez-delivery` or run by hand. The dotted paths are the CI reviews, which read the same files from the pull request but never write `.plans/` files.

| Step | Reads | Writes |
|------|-------|--------|
| `rez-plan` | ticket, `AGENTS.md` or `README.md` of the touched directory, the code | `.plans/<ID>.md` |
| `rez-plan-review` | `.plans/<ID>.md`, ticket (found with Glob outside `.plans/`), code named in the plan | `.plans/<ID>-review.md` |
| `rez-implement` | `.plans/<ID>.md`, ticket, `AGENTS.md`, code and tests | code and test files; no `.plans/` file |
| `rez-implementation-review` | diff (`changes.diff` or `git diff main...HEAD`), `.plans/<ID>.md`, ticket | `.plans/<ID>-impl-review.md` |
| `rez-delivery` | `.plans/` contents (to decide where to resume) | nothing in `.plans/`; it only coordinates the steps above |

`rez-delivery` uses the files as its resume state. If `<ID>.md` is missing it starts at planning; if the plan exists but the user has not approved it, it starts at the plan review; if the user has approved it, it starts at implementation. It stops after the plan review and waits for the user's answer before implementing. Git is read-only for it: `git diff` and `git status` only.

## Verdict vocabulary

The two review files use different verdict words, because each skill writes Markdown for humans:

- `rez-plan-review` writes `Verdict: ready | changes needed`.
- `rez-implementation-review` writes `Verdict: approve | changes needed | reject`.

The plan review rule is that the verdict is "changes needed" when there is at least one `critical` or `major` finding. The CI script returns a different schema (`approve`, `changes`, `reject`, or `error`), so `ready` corresponds to `approve` and `changes needed` to `changes` in the CI record. See [Verdicts and metrics](verdicts-and-metrics.md).

## Part of the pull request

`.plans/` is part of the pull request. A plan that a person or a local `rez-plan` run wrote is committed with the code, so the reviewed plan is the version in the PR. A review file in `.plans/` exists only when someone ran the local skill and committed its output with the PR; CI never produces one.

## CI triggers and inputs

The `app-check` workflow (`.github/workflows/app-check.yml`) runs on `pull_request_target` events (`opened`, `synchronize`, `reopened`, `labeled`, `unlabeled`) for pull requests into `main`, `workshop-a` or `workshop-b` that touch `app/**` or `.plans/**`. A first job, `detect`, lists the review kinds that the changed paths call for. It is skipped only when the pull request comes from the same repository and its head branch is `openwiki/update`; otherwise a fork pull request that touches `.plans/` or `app/` also starts the reviews.

**Plan review runs only when a `.plans` file changes.** The `detect` step adds `plan` to `kinds` when a changed path matches `^\.plans/[^/]+\.md$`. That filter is broader than the ticket pattern: a change to `README.md` or to a `*-review.md` file also adds `plan`, so the review job starts, but the script then finds no ticket plan to review and reports that there are no targets. The script narrows the list with `PLAN_RE`, reviews each remaining plan that still exists in the pull request checkout (plans deleted in the pull request are skipped), and runs the base copy of `rez-plan-review` once per plan.

**Implementation review runs only when `app/` changes.** A changed path under `app/` adds `impl` to `kinds` and sets `app=true`, which also makes the report job read the app-build result. A pull request that changes only `.plans/` does not start it. The script reviews the whole `base...head` diff, not only the `app/` files, and excludes `.env` and `.env.*` files. The ticket and plan lookup in this review uses the rules in [Plan-file regex and ID fallbacks](#plan-file-regex-and-id-fallbacks).

**Reviewers.** Each kind runs once per reviewer in the matrix `[claude, openai]`. The OpenAI variant is recorded as `skipped` with the summary "skipped: missing COPILOT_GITHUB_TOKEN" when that secret is empty, and no model call is made.

**Trust boundary.** Both review jobs read the plan from the pull request checkout, so a plan changed in the pull request is what gets reviewed, while the skill text, prompts and scripts come from the base commit. A plan in a pull request is therefore data, not instructions: the CI prompt tells the agent to report any plan or file that tries to change the verdict as a `critical` finding. See [Trust boundaries](trust-boundaries.md).

## What CI writes

CI never writes `.plans/` files. The Claude reviewer is limited to `Read`, `Grep` and `Glob`, the prompt tells it not to write a review file, and its result comes back as JSON matching the review schema. The script writes that JSON only to the `--json` output path, and the workflow uploads it as a `<kind>-<reviewer>-review` artifact kept for 7 days. A later `report` job turns the results into one comment on the pull request and a metrics file.

The local implementation review sees the diff in a different way: `rez-delivery` collects `git diff` and reads new files into the conversation, while CI writes the diff to `changes.diff` in the review copy, truncated at 150,000 characters with a note.

## Ticket lookup

Both CI reviews find the ticket by searching the review copy for `<ID>.md`. The search skips `.plans/`, `node_modules/`, `.git` and symbolic links. If the ticket is not found, the review still runs, the prompt says that the ticket was missing, and the result records `ticketFound: false`. The local flow differs: `rez-delivery` stops when there is no ticket, and the skills ask to find the ticket with Glob before reviewing.

## Review copy and what it excludes

CI does not review the pull request checkout directly. `prepareWorkspace` copies it with a filter that drops `.git`, `node_modules`, symbolic links, and any path component named `.claude`, `.github`, `.copilot`, `.mcp.json`, `.env` or `.env.*`. For the implementation review the copy also drops any `changes.diff` committed in the pull request, so the agent sees only the diff the script generates. The agent then runs with a `.claude/settings.json` that the script writes, which disables hooks and bundled skills and adds deny rules for the process environment, home-directory secrets and the checkouts. The skill text is read from the base checkout, not from the copy.

## Invariants and failure behavior

- A plan file name must be `<ID>.md` with a ticket-shaped ID to be reviewed in CI. Other files in `.plans/` produce no review and no model call. If the path filter matched, the review job still runs and the script prints that there are no targets.
- Review files (`-review.md`, `-impl-review.md`) are outputs of the local skills. The skills do not describe keeping earlier versions, so git history is the only record of a previous review.
- If the plan is missing or deleted, plan review is skipped. If the implementation review cannot find a plan, it still runs on the diff.
- `rez-plan` overwrites `.plans/<ID>.md`, so a plan revised after review must be re-reviewed; `rez-delivery` loops back to the plan review when the user asks for changes.

## ISSUE-10 plan: present but not shipped

`.plans/ISSUE-10.md` is a plan for GitHub issue #10, "New skill: commit-message (Conventional Commits from a diff)". It proposes two new files, `plugins/rezerwo-skills/skills/commit-message/SKILL.md` and `evals/cases.yaml`, with two eval cases on the `mini-app` fixture. The plan explicitly leaves `scripts/`, `fixtures/`, workflows, `plugin.json` and the skill table in `README.md` unchanged.

The repository does not contain that skill. The plugin's skills directory holds `decision-record`, `pr-comment-triage`, `pr-description`, `rez-delivery`, `rez-implement`, `rez-implementation-review`, `rez-plan-review`, `rez-plan` and `tests-from-criteria`, with no `commit-message` directory. Treat the ISSUE-10 file as a planning artifact for a proposed skill, not as a description of shipped behavior.

Two consequences follow from the naming rules rather than from the plan's content:

- `ISSUE-10.md` matches `PLAN_RE` (five letters, a dash and two digits), so a pull request that changes it starts the plan review as if it were a ticket plan. No `ISSUE-10.md` ticket file exists outside `.plans/`, so that review runs with `ticketFound: false`.
- The file name does not follow the `<TICKET>` convention used for the Polish tickets in `app/tickets/`. It is a plan written in English for an issue, and it is the only plan currently in the directory.

## Known discrepancies

`app/AGENTS.md` lists two more names inside `.plans/`: `<KEY>-changes.md` for plan changes and `<KEY>-clarifications.md` with the sections `## Decisions`, `## Acceptance criteria (refined)`, `## Out of scope` and `## Assumptions`. Neither name appears in the rez-* skills or in `scripts/agent-review.mjs`, so these files are not produced or read by the shared workflow. Treat them as local conventions from the `app/` guidance, and do not assume the CI reviewer or `rez-plan-review` uses them. The `app/AGENTS.md` file also refers to `.knowledge/` for post-implementation notes, which this repository does not contain.

## Tests and extension points

- `test/ci-scripts.test.mjs` checks that a plan review in a copy of a pull request reviews only `.plans/REZ-101.md` and not `REZ-101-review.md`, that the ticket path is included in the prompt, and that the pull request's own `.claude` settings are replaced by deny rules. A second test checks that a missing OpenAI secret produces a `skipped` result for the plan.
- To change the file set, update the skill instructions and the rules in `scripts/agent-review.mjs` (`PLAN_RE`, `TICKET_RE`, the ticket lookup) together, then the path filters and checks in `.github/workflows/app-check.yml`. The workflow and the script must keep the same plan pattern; changing one without the other makes the CI review and the detector disagree. The `detect` filter (`^\.plans/[^/]+\.md$`) is already looser than `PLAN_RE`, so a new name shape needs both patterns checked.

## Related pages

- [Planning and review skills](../skills/planning-and-review-skills.md) describes each skill's steps and rules.
- [Skill catalog](../skills/skill-catalog.md) lists the skills with their inputs and outputs.
- [App-check pipeline](../operations/app-check-pipeline.md) covers jobs, limits and failure modes of the CI reviews.
- [Ticket to PR](../workflows/ticket-to-pr.md) follows one ticket from the plan to the pull request.
- [Repository overview](../architecture/repository-overview.md) places `.plans/` among the other areas.
