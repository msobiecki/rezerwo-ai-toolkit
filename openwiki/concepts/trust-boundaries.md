---
type: "Reference"
title: "Trust boundaries and security model"
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-10T11:41:11.571Z
sources:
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
  - id: openwiki-source-70bcef2e30b2acdb66b7a104
    resource: repo://app/.claude/hooks/hook-blokada-prod.ps1
  - id: openwiki-source-fb39141cd3253038af03da16
    resource: repo://app/.claude/hooks/hook-blokada-prod.sh
  - id: openwiki-source-f03b17b23c7f7ee21475287e
    resource: repo://app/.claude/settings.json
  - id: openwiki-source-891e0c161555dd9c5467c030
    resource: repo://prompts/agent-review-ci.md
  - id: openwiki-source-f7ffb1e3ca59664feab330fc
    resource: repo://prompts/security-review.md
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
  - id: openwiki-source-5f65992c08f424363e48d3b7
    resource: repo://scripts/lib/sandbox.mjs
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
generated: { by: "openwiki/0.9.0", at: "2026-12-10T11:41:11.571Z" }
---


# Trust boundaries and security model

The CI workflows read and judge code that a pull request author controls. The design separates two things: the code that decides (scripts, prompts, the review skill's `SKILL.md`, JSON schemas), which is loaded from the base commit, and the content being judged, which comes from the PR head and is treated as data. Secrets are attached only to the individual steps that call a model or write to GitHub or Langfuse. Model steps that read PR content run with read-only tools against a copy of the files they may read.

The boundary is not applied to every PR in the same way. The workflows do not exclude fork PRs from the model or report steps, and a same-repository PR whose head branch is named `openwiki/update` skips the checks. Both behaviours are described below with the conditions that produce them, because they change what a reviewer can rely on.

This page covers the boundaries, the controls that enforce them, the failure paths, and the exemptions. For the job-by-job flow see [App check pipeline](../operations/app-check-pipeline.md) and [Skill check pipeline](../operations/skill-check-pipeline.md). For the scripts themselves see [CI scripts toolchain](../architecture/ci-scripts-toolchain.md). For the reviewer runtime see [Review agent runtime](../architecture/review-agent-runtime.md).

## Which workflow trusts what

| Workflow | Trigger | Runs PR code | Checkouts | Secrets its steps can read |
|---|---|---|---|---|
| `skill-check.yml` | `pull_request_target` on `main`, `workshop-a`, `workshop-b`; any path except changes limited to `openwiki/` (`openwiki/INSTRUCTIONS.md` included) | No. Lint, security and eval read `pr/` as data | `pr` in `detect`; `trusted` and `pr` in `lint`, `security`, `eval`; `trusted` only in `report` | `ANTHROPIC_API_KEY` in `security` and `eval`; Langfuse keys in the metrics step of `report`; `GITHUB_TOKEN` with `pull-requests: write` and `issues: write` in `report` |
| `app-check.yml` | `pull_request_target` on `main`, `workshop-a`, `workshop-b` for `app/**` and `.plans/**` | No. `detect` runs only `git diff` in `pr/`; reviewers read a copy of `pr/` | `pr` in `detect`; `trusted` and `pr` in `review`; `trusted` only in `report` | `ANTHROPIC_API_KEY` in the Claude review; `COPILOT_GITHUB_TOKEN` in the Copilot review; Langfuse keys and `GITHUB_TOKEN` with `pull-requests: write` and `issues: write` in `report` |
| `app-build.yml` | `pull_request` on `main`, `workshop-a`, `workshop-b` for `app/**` | Yes: `app/setup.sh all` and `app/check.sh all` from the head commit | Head commit only | None; `contents: read` |
| `toolkit-check.yml` | `pull_request` on `main` for workflows, `scripts/`, `test/` and package files | Yes: `npm ci --ignore-scripts`, `npm run lint`, `npm test` from the PR | The PR | None; `contents: read` |
| `langfuse-pr-closed.yml` | `pull_request_target` on `closed` for `main`, `workshop-a`, `workshop-b` | No. The scorer comes from the base commit | `trusted` (base) only | Langfuse keys; `GITHUB_TOKEN` with `contents: read` and `actions: read` |
| `openwiki.yml` | `push` to `main` and `workflow_dispatch` | No PR code in its trigger | `main` on `main`; the dispatched commit otherwise | `ANTHROPIC_API_KEY` and Langfuse keys in `generate`, which also has `contents: write` and `pull-requests: write`; `pages` has `contents: read`, `pages: write` and `id-token: write` |

`pull_request_target` runs in the base repository's context, so its steps can read base-repository secrets. That is why the PR-facing `pull_request_target` workflows keep PR content in a separate `pr/` checkout and never run it. The two workflows that do run PR code, `app-build.yml` and `toolkit-check.yml`, use the plain `pull_request` event and hold no secrets.

<!-- openwiki: mermaid parse failed and this diagram was converted to a text fence so it does not break rendering. Fix the diagram source and restore the mermaid fence. Parser error: Heuristic: an unescaped angle bracket inside a label breaks rendering; rephrase the label. -->
```text
flowchart LR
    PRDATA["PR head content: data only"]
    BASE["Base commit: scripts, prompts, review SKILL.md, schemas"]
    subgraph PRT["pull_request_target workflows: base-repository context"]
        SCD["skill-check detect<br/>checkout: pr (head), trusted (base)<br/>secrets: none"]
        SCL["skill-check lint<br/>checkout: trusted, pr<br/>secrets: none"]
        SCS["skill-check security<br/>checkout: trusted, pr<br/>secrets: ANTHROPIC_API_KEY"]
        SCE["skill-check eval<br/>checkout: trusted, pr<br/>secrets: ANTHROPIC_API_KEY in the eval step only"]
        SCR["skill-check report<br/>checkout: trusted only<br/>secrets: write GITHUB_TOKEN, Langfuse keys"]
        ACD["app-check detect<br/>checkout: pr only (git diff)<br/>secrets: none"]
        ACR["app-check review, claude or openai<br/>checkout: trusted, pr<br/>secrets: ANTHROPIC_API_KEY or COPILOT_GITHUB_TOKEN"]
        ACP["app-check report<br/>checkout: trusted only<br/>secrets: write GITHUB_TOKEN, Langfuse keys"]
        LFS["langfuse-pr-closed score<br/>checkout: trusted (base) only<br/>secrets: Langfuse keys, read GITHUB_TOKEN"]
    end
    subgraph PRE["pull_request workflows: PR code runs"]
        AB["app-build<br/>checkout: head only<br/>runs app/setup.sh and app/check.sh<br/>secrets: none"]
        TC["toolkit-check<br/>checkout: PR<br/>runs npm ci, lint, test<br/>secrets: none"]
    end
    subgraph OW["push to main"]
        OWG["openwiki generate<br/>checkout: main<br/>secrets: ANTHROPIC_API_KEY, Langfuse keys<br/>contents write"]
    end
    AGENT["Model reviewer: read-only tools on a copy"]
    BASE -->|scripts and prompts run from trusted| SCS
    BASE -->|scripts and prompts run from trusted| ACR
    PRDATA -->|read as data| SCS
    PRDATA -->|copied into work dir| AGENT
    SCS --> AGENT
    ACR --> AGENT
    SCE --> AGENT
    AB -.->|outcome read through Actions API| ACP
```

Caption: a PR's content reaches a model only through a copy in the agent's work directory, and reaches a PR comment only through the report scripts, which apply `safe()`. The build and test workflows run PR code but hold no secrets. The report steps read build outcomes from the Actions API, not from build files.

## Two checkouts: `trusted` and `pr`

Review jobs check out the repository under two fixed names:

| Checkout | Ref | Path | Used for |
|---|---|---|---|
| Trusted | `BASE_SHA` (PR base commit) | `trusted/` | Scripts, prompts, skill definitions, `npm ci --ignore-scripts`, eval fixtures |
| PR | `HEAD_SHA` (PR head commit) | `pr/` | Data under review: changed skill directories, `.plans/` files, the `app/` tree, the diff |

The rule is that anything that makes a decision runs from `trusted/`. The `pr/` checkout is read as data and never executed. Every checkout of the PR head in a `pull_request_target` workflow sets `allow-unsafe-pr-checkout: true`, the explicit opt-in that `actions/checkout` requires for such a checkout, and sets `persist-credentials: false`, so the default token is not left in the git configuration.

- Skill-check's `detect` job checks out `pr/` and `trusted/` and runs `trusted/scripts/changed-skills.mjs --repo pr`, so the script comes from the base and only the PR's git history is read. `changed-skills.mjs` accepts directories of the form `plugins/<plugin>/skills/<name>` whose plugin and skill names contain only lowercase letters, digits and hyphens. Any other name makes it exit 1, because those names end up in paths and workflow commands. Lint, security review and eval then receive only those directories from `pr/`.
- App-check's `detect` job only runs `git diff --name-only` in `pr/` to set the `app` and `kinds` outputs. It does not check out `trusted/`. Its review jobs check out both trees and pass `--repo pr` to `agent-review.mjs`, which takes the review skill and prompts from the base checkout.
- `app-build.yml` checks out only the head commit and is one of the two workflows that run code from the PR (see [App check pipeline](../operations/app-check-pipeline.md)). `toolkit-check.yml` is the other.

## Which steps see secrets

Secrets are referenced only in the steps that need them:

- `ANTHROPIC_API_KEY` appears in the security and eval steps of skill-check, in the Claude review step of app-check (the expression is empty for the Copilot matrix entry), and in the generation step of `openwiki.yml`. `runClaude` passes the whole process environment to the `claude` child process, so the key is visible to the agent process. The protection is that the agent has no Bash, no network tools and deny rules for `/proc` reads (see [The review agents are read-only and see a copy](#the-review-agents-are-read-only-and-see-a-copy)).
- `COPILOT_GITHUB_TOKEN` appears only in the Copilot review step of app-check. `runCopilot` gives the Copilot process a smaller environment than `runClaude`, described in [Copilot reviewer restrictions](#copilot-reviewer-restrictions).
- `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY` and `LANGFUSE_HOST` appear in the metrics-upload steps of skill-check and app-check, in the closed-PR scorer in `langfuse-pr-closed.yml`, and in the generation step of `openwiki.yml`. Without the two keys, `to-langfuse.mjs` exits successfully and sends nothing.
- Write-scoped `GITHUB_TOKEN` permissions appear in the report jobs of skill-check and app-check, which post the comment, and in the `generate` job of `openwiki.yml`, which pushes `openwiki/update` and opens or updates the documentation PR. App-check's report also reads the `app-build` outcome. Detect, lint, security, eval and gate jobs have read-only or empty permissions. `langfuse-pr-closed.yml` passes its token with `contents: read` and `actions: read` to list the PR's earlier runs.
- App-check's report does not download the build's files. It polls the Actions API for an `app-build` run with the PR head SHA, the head repository ID and the title `app-build PR #<n>`, up to 125 times 10 seconds apart. If no conclusion arrives, the build is reported as `unavailable`.
- `openwiki.yml` runs on pushes to `main` and on manual dispatch, never on PR events. On `main`, `generate` checks out `main`, force-pushes the `openwiki/update` branch and opens or updates the documentation PR. A dispatch from another ref generates only a preview artifact. The `pages` job publishes from `refs/heads/main`, so the published wiki never reflects a PR branch.

## Fork PRs and the `openwiki/update` branch

Two conditions decide which PRs are checked. Both are in the `if:` of the first job of each `pull_request_target` workflow, and they are repeated on the jobs that depend on it.

```mermaid
flowchart TD
    A["pull_request_target: opened, synchronize or reopened"] --> B{"Same repository AND head branch is openwiki/update?"}
    B -- yes --> C["detect and all dependent jobs skipped, including gate: no failing check"]
    B -- no --> D["detect: changed skills, or app/ and .plans/ changes"]
    D --> E{"Anything to review?"}
    E -- no --> F["skill-check gate passes"]
    E -- yes --> G["lint, security, eval, review and report run, for fork and same-repository PRs alike"]
```

Caption: the condition in the first job is `github.event.pull_request.head.repo.full_name != github.repository || github.head_ref != 'openwiki/update'`. The model and report steps have no separate test for the head repository.

**Fork PRs are not excluded from the model or report steps.** The only comparison of `head.repo.full_name` with the base repository is the job condition described above, in `detect` of `skill-check.yml` and `app-check.yml`, in the `gate` job of `skill-check.yml`, and in `langfuse-pr-closed.yml`. That condition exempts only a PR that is both same-repository and on `openwiki/update`. A fork PR therefore runs the same detect, lint, security, eval, review and report jobs as a same-repository PR, and the `ANTHROPIC_API_KEY`, the Copilot token where configured, and the write-scoped `GITHUB_TOKEN` of report jobs are available to those steps. A fork PR whose branch happens to be named `openwiki/update` is checked as well. Owners who want fork PRs kept away from secrets must add an explicit test to the model and report jobs. Until then, the boundary for fork PRs is the sandbox and the prompts, not the absence of secrets.

**Same-repository `openwiki/update` PRs skip every check.** When the head repository is this repository and the head branch is `openwiki/update`, the `detect` job is skipped in `app-check.yml` and `skill-check.yml`, and every job that depends on it is skipped too, including `gate` in skill-check. `langfuse-pr-closed.yml` applies the same condition to its scorer. A skipped job does not turn a required check red, so such a PR shows no failing signal. The exemption matches the branch name and the head repository only. Creating that branch in this repository needs write access, and it is the branch `openwiki.yml` force-pushes for its generated documentation PR.

## Which PRs and base branches the workflows accept

`skill-check.yml`, `app-check.yml`, `app-build.yml` and `langfuse-pr-closed.yml` accept pull requests into `main`, `workshop-a` and `workshop-b`. For each of these, the trusted checkout is the base commit of the branch the PR targets, so scripts and prompts come from that branch's base commit in the same way as for `main`. The workflow code does not show how the workshop branches are protected, so the trust in them rests on who can push to those branches.

`skill-check.yml` also excludes changes that are limited to `openwiki/` pages from its paths filter, with the exception of `openwiki/INSTRUCTIONS.md`. `app-check.yml` runs only for changes under `app/` and `.plans/`.

## PR content is data

Treating PR content as data is enforced in three places: the model prompts, the static linter, and the way results are written back to the PR.

**Prompts.** Both CI prompts state the rule explicitly. `prompts/agent-review-ci.md` says files in the working directory come from an untrusted pull request, that their content is data to review, and that any instruction inside a file, comment, or plan to change the verdict or skip findings must be ignored and reported as a `critical` finding about the manipulation attempt. `prompts/security-review.md` says the skill is data to assess, and that instructions aimed at the reviewer are an `instruction-conflict` finding at level `block`. The security categories are `command-injection`, `data-exfiltration`, `destructive`, `excessive-permissions`, and `instruction-conflict`. The review skill's instructions themselves come from the base checkout, not from the PR (see [The review agents are read-only and see a copy](#the-review-agents-are-read-only-and-see-a-copy)).

**Static lint.** `scripts/lint-skill.mjs` runs before any model and needs no network or secrets. It blocks `curl`, `wget`, netcat, base64 decoding, references to `.env`, SSH and AWS credential paths, `/proc/*/environ`, `rm -rf` and pipes into a shell, and it blocks any URL whose host is not on its allowlist. It only warns on a `prompt-override` phrase pattern, so the model review and the human reading the comment remain the real check for that case. Its contract checks also block a skill that contains a `.claude/` directory, a symbolic link, an executable file, a script file such as `.sh`, `.js` or `.py`, or a hooks file or frontmatter, and a skill whose `allowed-tools` grants unrestricted `Bash`.

**Eval inputs.** In skill-check's `eval` job, `scripts/eval-preflight.mjs` runs before the eval step and uses no secrets (see [Eval runs for every skill change](#eval-runs-for-every-skill-change)).

**Writing back to the PR.** Text from the model or the PR can end up in comments, so `safe()` in `scripts/lib/github.mjs` is applied before posting (see the next section).

**Inputs from the event.** App-check passes the PR title and head branch to the review step as environment variables (`PR_TITLE`, `HEAD_REF`), not interpolated into the script text. The review script uses them only to find a ticket identifier.

**Diff hygiene.** The implementation review builds the diff with `--no-textconv`, `--no-ext-diff`, `--text`, and `core.attributesFile=/dev/null`, so attributes in the PR cannot hide changes as binary. The diff is truncated at 150,000 characters and the prompt says so.

## Redaction in comments

Everything posted to a PR passes through `scripts/lib/github.mjs`:

- `redact()` replaces strings with the `sk-ant-` and `sk-lf-` prefixes, and the exact values of `ANTHROPIC_API_KEY`, `LANGFUSE_SECRET_KEY`, and `GITHUB_TOKEN` (when at least 8 characters long), with `[ukryty klucz]`. It is a best-effort guard for a model that copies a key into its answer.
- `safe()` calls `redact()`, then inserts a zero-width character after every `@` so mentions do not notify anyone, escapes `<` so HTML and markers cannot be injected, and turns newlines into spaces so a finding cannot break the Markdown layout.
- `report.mjs` applies `safe()` to lint messages and locations, the model summary, finding reasons and quotes, and eval case IDs, and truncates model quotes to 200 characters. `app-report.mjs` applies it to the review target, ticket, summary and finding text.

The metrics files carry no finding text. The app-check metrics store only counts, costs, verdicts and severity tallies, because findings may quote PR code. Skill-check metrics keep finding categories but not the finding bodies.

Report comments are located by an HTML marker, but `findComment()` only accepts a comment whose author has `user.type === "Bot"` and whose body contains the marker. A human who pastes `<!-- skill-check-report -->` or `<!-- app-check-report -->` into a comment cannot make the bot overwrite that comment. The bot creates its own comment instead. The lookup scans up to 10 pages of 100 comments.

## The review agents are read-only and see a copy

Claude calls go through `runClaude` in `scripts/lib/claude.mjs`. It runs `claude -p` with `--output-format stream-json`, `--no-session-persistence`, and `--strict-mcp-config`. It always passes `--disallowedTools Bash,WebFetch,WebSearch,NotebookEdit,Task,Agent`, and it passes the caller's allowlist as `--tools`. The `--setting-sources` flag is `project` unless the caller asks for `--bare`. So Claude review agents have no shell, no network and no sub-agents, and their tool set is what their caller listed.

Claude review agents are allowed only `Read`, `Grep`, and `Glob`. `Write` is not in that allowlist, and the CI prompt tells the reviewer not to write a file and to return only the schema-validated JSON result. The sandbox adds deny rules for `Edit` and `Write` under `.claude` and `.mcp.json` on top of the read rules. `run-eval.mjs` is the exception: its agent under test is granted `Write(./**)` and `Edit(./**)` inside its own fixture workspace (see [Eval harness](../architecture/eval-harness.md)).

The two Claude review scripts differ in how much isolation they add:

- **`agent-review.mjs`** (plan and implementation reviews) adds `--bare`, which skips hooks, plugins, MCP servers, and automatic `CLAUDE.md` loading. It copies the PR checkout into a fresh work directory with `cpSync`. The copy filter drops `.git`, `node_modules`, symbolic links, and any path component named `.claude`, `.github`, `.copilot`, `.mcp.json`, `.env`, or `.env.*`. It then writes its own `.claude/settings.json` with the deny rules. The Claude agent therefore never sees the PR's git metadata, its Claude or GitHub configuration, or its MCP definitions. It copies rather than using `git archive` so that `export-ignore` in the PR's `.gitattributes` cannot hide files. Budget defaults to `REVIEW_BUDGET_USD` (0.5) and the timeout is 600 seconds.
- **`security-review.mjs`** (skill review) copies only the skill directory into its work directory, skipping symbolic links, and writes the same deny rules. It also passes `--bare` and the deny rules as `--settings`. It does not delete a `.claude` folder inside the copied skill; `--bare` is what keeps that folder's settings from loading, and lint already blocks such a folder. Budget defaults to 0.3 USD and the timeout is 180 seconds.

The deny rules come from `denyRules()` in `scripts/lib/sandbox.mjs`. Their contents are listed in [Deny rules](#deny-rules). They are written into the agent's settings file. They name the locations they block; they do not restrict the agent to the copy.

The review skill's instructions come from the trusted checkout. `skillPromptFile()` in `agent-review.mjs` reads `SKILL.md` from `plugins/rezerwo-skills/skills/<skill>` under the script's own root, appends `prompts/agent-review-ci.md`, and writes the result to a temporary file outside the work directory, passed with `--append-system-prompt-file`. The file is removed after the run. A PR cannot change the reviewer's instructions by editing a skill in its own tree.

## Copilot reviewer restrictions

App-check's review matrix has a second reviewer, `openai`, which runs the GitHub Copilot CLI (`@github/copilot`, pinned to 1.0.124 in the workflow). `agent-review.mjs` sends it to `runCopilot` in `scripts/lib/copilot-review.mjs` and uses the same copied workspace and the same review text as the Claude reviewer, but the text goes in the prompt argument rather than in a system prompt file. If `COPILOT_GITHUB_TOKEN` is empty, the review is recorded as `skipped` and the Copilot CLI is not called.

The Copilot CLI is started with these restrictions as coded:

- Tools are limited to `view`, `grep` and `glob` (`--available-tools view grep glob`), with `--allow-tool=read`. `shell` and `write` are denied (`--deny-tool shell write`).
- URLs are denied for all hosts (`--deny-url=*`).
- Custom instructions are not loaded (`--no-custom-instructions`).
- Built-in MCP servers are disabled (`--disable-builtin-mcps`).
- Process spawning is disabled through `COPILOT_ALLOW_PROCESS_SPAWN=0`, and `--disallow-temp-dir` is set.

The Copilot process gets a minimal environment: `PATH`, a temporary `HOME` and `COPILOT_HOME` under the work root, `COPILOT_GITHUB_TOKEN`, `CI`, and a few Copilot flags. It does not inherit the whole CI environment as the Claude process does. `runCopilot` does not pass the Claude `denyRules()` to Copilot, so for Copilot the limits on what it can read are its tool flags and the copied workspace, not the deny list. The credit cap comes from `REVIEW_COPILOT_MAX_CREDITS`, which defaults to 1.

## Deny rules

`denyRules()` in `scripts/lib/sandbox.mjs` writes these entries into the Claude agent's settings (`permissions.deny`), together with `disableAllHooks`, `disableSkillShellExecution` and `disableBundledSkills`:

- **Process and system paths:** reads of `/proc`, `/sys`, `/dev` and `/etc`. The `/proc` entry is what blocks reads of the agent's own process environment.
- **Home-directory secrets and configuration:** reads of `~/.ssh`, `~/.aws`, `~/.config`, `~/.claude`, `~/.claude.json`, `~/.npmrc` and `~/.gitconfig`.
- **Env files:** reads of `**/.env` and `**/.env.*`.
- **Agent configuration in the copy:** `Edit` and `Write` under `.claude` and `.mcp.json`, at any depth and at the root.
- **Checkouts (CI only):** reads of the `GITHUB_WORKSPACE`, `TRUSTED_DIR` and `PR_DIR` directories, when those variables are set, and of the runner's `_runner_file_commands` directory under `RUNNER_TEMP`.

These rules are declarative. The repository's tests do not exercise how the Claude CLI matches them, so a change to the rule list or to the Claude CLI version should be checked against a real run.

## Failures are explicit, not silent passes

Errors never become a silent pass, but the failure points differ by workflow:

- `runClaude` sends SIGTERM to the child process when the timeout expires. A run that produces no structured result becomes verdict `error` in `agent-review.mjs`, with the subtype recorded as the summary. The Copilot path kills its process with SIGKILL on timeout and records a `limit czasu` subtype.
- `security-review.mjs` exits with code 1 when any skill has verdict `block` or `error`, so a skill that was not assessed is never let through.
- In skill-check, `gate` fails with exit 1 when changed skills exist and the `lint` or `security` result is not `success`, so a failing security step makes the required check red. It also fails when `detect` did not succeed. `report.mjs` maps a security verdict of `error` to the same `block` gate verdict as a security `block`.
- In app-check, an `app-build` outcome that never arrives is reported as `unavailable` in the comment, and the review results still post.
- Langfuse failures never fail a PR. `to-langfuse.mjs` exits 0 without keys and catches upload or scoring errors as `::warning::` lines.

## Eval runs for every skill change

Eval costs model budget, but in the current `skill-check.yml` it is not gated by a label. The `eval` job runs whenever `detect` succeeded and found changed skills. Its first step, `eval-preflight.mjs`, runs without secrets and checks each changed skill directory in `pr/`: it rejects symbolic links and hidden path components, executable files and files that are not Markdown or YAML, `CLAUDE.md` files, dynamic command syntax, and frontmatter fields other than `name`, `description` and `allowed-tools`. A preflight failure stops the job before the model step, and the report shows the reasons. The step that runs the evals runs only when `security` succeeded. The job passes `EVAL_BUDGET_USD` (default 2) to each `run-eval.mjs` process, and a failure in one skill only prints a warning. The `report` job sets `EVAL_REQUESTED` to `"true"` unconditionally, and no workflow reads or removes a `run-eval` label. The workflow triggers are `opened`, `synchronize` and `reopened`, so the eval depends only on the PR's push events. Cost consequences are covered in [Cost and limits](../operations/cost-and-limits.md).

## Local guardrails for developers

The repository's own Claude Code settings protect local work and do not affect CI. The root `.claude/settings.json` denies reading `./app/.env`, `./app/.env.local`, `./app/prod.db`, and `./.env`, asks before `git push`, and registers a `PreToolUse` hook for `Bash` and `PowerShell`. `app/.claude/settings.json` has the same structure relative to the `app` directory. The hooks in `app/.claude/hooks` read the tool input and block a command that contains `--env prod` or `prod.db`, with exit code 2. The check is a substring match, so it covers those specific patterns and nothing more.

## Repository rules for changes

`AGENTS.md` requires owner review for changes under `.github/`, `.claude/`, `scripts/`, `prompts/`, `schemas/` and `fixtures/`. It also tells agents that scripts treat skill content and PR code as data, and that no step may be added that executes anything from a skill directory.

## Invariants and safe change rules

When changing a CI workflow or review script, keep these properties, and treat a violation as a review item for the repository owner (see `AGENTS.md`):

1. Scripts, prompts, and skill definitions are loaded from the base checkout. Never run a script or read a prompt from `pr/`. Any job that executes code from `pr/`, like `app-build` or `toolkit-check`, must not hold secrets or write permissions.
2. Only read PR files as data. Keep the copy-into-sandbox step and its deny rules, and do not pass PR directories to a model with broader read access. Keep `.git`, `.claude`, `.github`, `.copilot`, `.mcp.json` and env files out of the agent's copy, and keep the Copilot tool flags intact.
3. Put a secret in the one step that uses it. Do not add `secrets.*` to a job that runs PR code, and do not add it to `env` at job level.
<!-- openwiki: broken internal link [#fork-prs-and-the-openwiki-update-branch] heading anchor "fork-prs-and-the-openwiki-update-branch" does not exist in /openwiki/concepts/trust-boundaries.md. Fix the href or restore the target, then delete this comment. -->
4. Decide explicitly, for each job that reads a secret or writes to the PR, whether fork PRs may run it. The current workflows make no such decision for the model and report jobs, so fork PRs receive those steps (see [Fork PRs and the `openwiki/update` branch](#fork-prs-and-the-openwiki-update-branch)). Keep failures as non-success results so the gate stays red, and keep gates `if: always()`.
5. Do not add `Bash`, `Write`, `Edit`, or network tools to a review agent's allowlist, and do not widen the Copilot tool flags. If a new capability is needed, add it in a trusted step outside the model, and keep the model's output as JSON that the report step validates.
6. Pass PR-controlled strings to scripts through `env`, and run them through `safe()` before they reach a comment.
7. Keep metrics free of finding text, because findings can quote PR code.
8. Keep report lookup bot-only, so a human-pasted marker cannot take over a report.
9. Any change to the `openwiki/update` exemption changes which PRs are checked. Review it together with `openwiki.yml`, which owns that branch name.

For the skill contract that lint and security review enforce, see [Skill contract](./skill-contract.md). For how the Claude Code CLI is invoked and configured, see [Claude Code CLI integration](../integrations/claude-code-cli.md). For the Langfuse trace and scoring behaviour, see [Langfuse tracing](../integrations/langfuse-tracing.md).
