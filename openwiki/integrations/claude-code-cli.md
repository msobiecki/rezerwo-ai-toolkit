---
type: integration
title: Claude Code CLI integration
description: How the repository invokes the Claude Code CLI in CI through runClaude, covering the 2.1.340 pin per workflow job, per-caller models, budgets, timeouts, tool allow-lists, bare mode, sandbox settings and stream parsing, plus the repository's own .claude settings, plugin install paths and the workshop onboard demo.
tags: [claude-code, cli, stream-json, ci, sandbox, skills, github-actions, plugin, workshop]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-10T11:41:11.571Z
sources:
  - id: openwiki-source-09160a15c85836458c6d2077
    resource: repo://.claude-plugin/marketplace.json
  - id: openwiki-source-7e4fe017dcca354288e6e2bd
    resource: repo://.claude/hooks/ping.sh
  - id: openwiki-source-1fe463fcf07912e5cdbb5a91
    resource: repo://.claude/settings.json
  - id: openwiki-source-a0abf8b3ea92b9e0014e5b8d
    resource: repo://.claude/skills/onboard/SKILL.md
  - id: openwiki-source-a93685e987641a3295111897
    resource: repo://.github/workflows/app-check.yml
  - id: openwiki-source-b27de6cbc17c225c5a526564
    resource: repo://.github/workflows/skill-check.yml
  - id: openwiki-source-ff0fc3c16fd4fc3132052fcb
    resource: repo://plugins/rezerwo-skills/.claude-plugin/plugin.json
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-0c46795906c98e75e014e395
    resource: repo://schemas/security-verdict.json
  - id: openwiki-source-dc1e0c2496af73906d0b3e46
    resource: repo://scripts/agent-review.mjs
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
generated: { by: "openwiki/0.9.0", at: "2026-12-10T11:41:11.571Z" }
---

# Claude Code CLI integration

The CI scripts under `scripts/` call the Claude Code CLI non-interactively. Every Claude call goes through one function, `runClaude` in [`scripts/lib/claude.mjs`](../../scripts/lib/claude.mjs). It spawns `claude -p`, reads the `stream-json` output line by line, and returns one normalized object. Three scripts use it:

- [`agent-review.mjs`](../../scripts/agent-review.mjs) runs the plan and implementation reviews from the `app-check` workflow when the reviewer is `claude`.
- [`security-review.mjs`](../../scripts/security-review.mjs) runs the model-based safety check on changed skills.
- [`run-eval.mjs`](../../scripts/run-eval.mjs) runs the candidate and reference variants of each eval case, plus the judge call.

The surrounding CI pipeline is described in [CI Scripts Toolchain](../architecture/ci-scripts-toolchain.md), the review runtime in [Review Agent Runtime](../architecture/review-agent-runtime.md), and the trust model behind the sandbox rules in [Trust Boundaries](../concepts/trust-boundaries.md).

The repository's own Claude Code files (`.claude/settings.json`, the `onboard` workshop skill and `.claude/hooks/ping.sh`) and the plugin marketplace are not inputs to these CI calls. They are covered in [Repository settings, plugin and workshop demo](#repository-settings-plugin-and-workshop-demo).

## Binary selection and version pin

`runClaude` picks the executable with `process.env.CLAUDE_BIN || "claude"`. `CLAUDE_BIN` therefore overrides the binary path. It is read on every call and is not a credential. The lint step does not touch it: `lint-skill.mjs` never calls `claude`, and the lint job in `skill-check.yml` installs no CLI and receives no `ANTHROPIC_API_KEY`.

Both workflows pin the version with `CLAUDE_CODE_VERSION: "2.1.340"` in their top-level `env` block. Jobs that run a model install the CLI globally with `npm i -g "@anthropic-ai/claude-code@${CLAUDE_CODE_VERSION}"`:

| Workflow | Job (step) | Installs Claude Code | Model caller |
|---|---|---|---|
| `skill-check.yml` | `security` ("Install script dependencies and Claude Code") | yes | `security-review.mjs` |
| `skill-check.yml` | `eval` ("Install script dependencies and Claude Code") | yes | `run-eval.mjs` |
| `app-check.yml` | `review`, matrix `reviewer: claude` ("Install Claude Code") | yes | `agent-review.mjs --kind plan` or `--kind impl` |
| `app-check.yml` | `review`, matrix `reviewer: openai` | no; installs `@github/copilot@1.0.124` instead | `agent-review.mjs --reviewer openai` (not `runClaude`) |
| `skill-check.yml` | `detect`, `lint`, `report`, `gate` | no | none |
| `app-check.yml` | `detect`, `report` | no | none |

In `app-check.yml`, the `review` job is a matrix over the review kinds (`plan` when a `.plans/*.md` file changed, `impl` when `app/` changed) and the reviewers (`claude`, `openai`). `ANTHROPIC_API_KEY` is set only on the `Review with skill from base` step, and only to the secret when the matrix reviewer is `claude`. In `skill-check.yml`, the key is set only on the `security` and `eval` model steps, not on the install steps.

## Call sites and options

Each caller passes its own model, budget, timeout, tool allow list and optional schema:

| Caller | Model (env, default) | Budget per call | Timeout | `allowedTools` | `bare` | Settings deny rules | Schema |
|---|---|---|---|---|---|---|---|
| `agent-review.mjs` (reviewer `claude`) | `REVIEW_MODEL`, `claude-sonnet-5-5` | `REVIEW_BUDGET_USD`, 0.5 | 600 s | `Read`, `Grep`, `Glob` | yes | inline `--settings` with `denyRules()` | `review-verdict.json` |
| `security-review.mjs` | `SECURITY_MODEL`, `claude-sonnet-5-5` | `SECURITY_BUDGET_USD`, 0.3 | 180 s | `Read`, `Grep`, `Glob` | yes | inline `--settings` with `denyRules()` | `security-verdict.json` |
| `run-eval.mjs` candidate and reference | `EVAL_MODEL`, `claude-sonnet-5-5` | `EVAL_CASE_BUDGET_USD`, 0.5 | default 300 s | `Skill`, `Read`, `Grep`, `Glob`, `Write(./**)`, `Edit(./**)` | no | none inline; project settings load from the fixture copy's `.claude/settings.json` | none |
| `run-eval.mjs` judge | `EVAL_JUDGE_MODEL`, `claude-haiku-5-5` | fixed 0.2 | 120 s | none (`--tools` empty, no `--allowedTools`) | yes | none inline; the workspace settings file is written but not loaded | `judge-verdict.json` |

The reviewer `openai` path of `agent-review.mjs` calls `runCopilot` from `scripts/lib/copilot-review.mjs` and does not use `runClaude`. If `COPILOT_GITHUB_TOKEN` is unset, the script records a `skipped` verdict instead of calling any model.

### Arguments

`runClaude` always builds these arguments:

- `-p <prompt>`, the prompt text, passed after a `--` separator.
- `--output-format stream-json` and `--verbose`, which produce one JSON event per line.
- `--setting-sources <value>`. The value is `project` normally, so project-level settings are loaded from the working copy. When `bare` is set, the value is an empty string and no project settings sources are requested.
- `--no-session-persistence`, so no session is stored after the run.
- `--strict-mcp-config`. The module passes no MCP configuration of its own.
- `--tools <names>`, built from `allowedTools` with any parenthesized specifier removed. For example, `Write(./**)` becomes `Write`. An empty allow list produces an empty `--tools` value.
- `--disallowedTools Bash,WebFetch,WebSearch,NotebookEdit,Task,Agent`, a fixed deny list applied to every caller regardless of `allowedTools`.

It adds these conditionally:

- `--bare` only when `bare` is set. The code comment says this strips hooks, plugins, MCP servers, and the automatic `CLAUDE.md`. It is set by `agent-review.mjs`, `security-review.mjs`, and the `run-eval.mjs` judge. The first two read untrusted pull request or skill content; the judge only sees model outputs.
- `--settings <json>` when `settings` is given. `agent-review.mjs` and `security-review.mjs` pass the deny rules inline, so they do not depend on project settings being loaded.
- `--append-system-prompt-file <path>` when `appendSystemPromptFile` is given.
- `--allowedTools <list>` only when the list is non-empty, with the full rule strings including specifiers. The judge passes an empty list, so the flag is omitted.
- `--model`, `--max-budget-usd`, and `--json-schema <json>` when the matching option is set. The schema is what fills `structured_output`.

### What the tool restrictions mean

The restrictions combine in four layers. The code only builds the arguments; the meaning below follows from the flag names and how each caller uses them:

| Layer | Source | Effect in these scripts |
|---|---|---|
| Available tools | `--tools`, from `allowedTools` names without specifiers | Limits the built-in tools offered to the model. The judge gets an empty list. |
| Pre-approved rules | `--allowedTools`, with full specifiers | Carries path-scoped rules such as `Write(./**)` and `Edit(./**)`. These specifiers reach the CLI only through this flag. |
| Fixed deny list | `--disallowedTools` | Removes `Bash`, `WebFetch`, `WebSearch`, `NotebookEdit`, `Task`, and `Agent` from every call. Adding a tool to `allowedTools` does not lift this list. |
| Path deny rules | `permissions.deny` in settings | Blocks reads of host and user secrets and of checkout directories, and blocks writes to agent configuration. See [Working copies and sandbox settings](#working-copies-and-sandbox-settings). |

Consequently, the review agents can only read, search, and glob inside their copy, and the eval agents can additionally load a skill and write or edit inside their fixture copy. The judge has no tools at all. Because `bare` makes `--setting-sources` empty, the judge does not load project settings either; its protection is the empty tool list.

## Where the skill text goes

Scripts deliver skill content in different ways. Only the review script puts `SKILL.md` into the system prompt:

- **`agent-review.mjs`**: for the `claude` reviewer, `skillPromptFile` reads the `SKILL.md` body from the trusted base checkout (`plugins/rezerwo-skills/skills/<skill>/SKILL.md`), appends `prompts/agent-review-ci.md`, and writes the result to a file under `workRoot()/prompts`. That file is passed with `--append-system-prompt-file`. It sits outside the review working directory, so the reviewed pull request cannot read or edit it. The file is deleted when the script finishes. The skill always comes from the base branch, never from the pull request.
- **`security-review.mjs`**: copies the skill directory into `skill/` inside a fresh work directory and sends `prompts/security-review.md` through `-p`. The skill is the data under review, not a system prompt.
- **`run-eval.mjs`**: copies the skill into `.claude/skills/<name>` of the fixture workspace, excluding `evals/` so the model cannot read the rubric. The `Skill` tool then loads it.

## Working copies and sandbox settings

Each model-running script works on a copy and never on the checkout that holds the scripts or the repository's own `.claude` directory. `writeAgentSettings(dir)` in [`scripts/lib/sandbox.mjs`](../../scripts/lib/sandbox.mjs) then writes `.claude/settings.json` into that copy with three disable flags (`disableAllHooks`, `disableSkillShellExecution`, `disableBundledSkills`) and `permissions.deny` from `denyRules()`.

`denyRules()` blocks:

- reads of `/proc`, `/sys`, `/dev`, and `/etc`;
- reads of `~/.ssh`, `~/.aws`, `~/.config`, `~/.claude`, `~/.claude.json`, `~/.npmrc`, and `~/.gitconfig`;
- reads of `.env` and `.env.*` files anywhere in the copy;
- `Edit` and `Write` of `.claude/**` and `.mcp.json` anywhere in the copy;
- reads of the `GITHUB_WORKSPACE`, `TRUSTED_DIR`, and `PR_DIR` checkouts when those variables are set, and of `RUNNER_TEMP/_runner_file_commands`.

Per-script preparation differs:

- **`agent-review.mjs`** copies the pull request checkout into a fresh directory under `workRoot()` with a filter, not a `git archive`. The filter drops `.git`, `node_modules`, symbolic links, and any path segment named `.claude`, `.github`, `.copilot`, `.mcp.json`, or `.env` / `.env.*`. For the `impl` kind it also drops any `changes.diff` from the checkout and then writes the diff it computed there. It calls `writeAgentSettings`, and passes the same deny rules inline with `--settings`.
- **`security-review.mjs`** creates a fresh work directory, copies only the skill into `skill/`, and calls `writeAgentSettings`. It also passes the deny rules inline with `--settings`.
- **`run-eval.mjs`** copies each fixture, applies the patch, removes `patches/` and `.claude`, and then calls `writeAgentSettings`. The judge also calls `writeAgentSettings`, but it has no tools and runs with `bare`, so that file is not relied on.

`cleanup(dir)` removes working directories unless `KEEP_RUNS` is set.

## Parsing the stream

`runClaude` consumes the child's stdout. The sequence below shows the path from a caller to the returned object.

```mermaid
sequenceDiagram
    participant Caller as Caller script
    participant Lib as runClaude
    participant CLI as claude process
    Caller->>Lib: prompt, cwd, tools, budget, schema
    Lib->>CLI: spawn CLAUDE_BIN with arguments, stdin ignored
    loop each stdout line
        CLI-->>Lib: stream-json event
        Lib->>Lib: collect skills, tools, denials, result
    end
    CLI-->>Lib: process closes
    Lib-->>Caller: ok, structured, subtype, costUsd, skillsInvoked
```

Caption: the caller spawns the CLI once and collects everything from the event stream before returning.

How the stream is handled:

- **Line splitting.** stdout chunks are appended to a buffer and split on `\n`. Each complete line is parsed as JSON. Blank lines and lines that fail to parse are skipped silently. Any remaining text is parsed when the process closes.
- **`assistant` events.** For each `tool_use` block in `message.content`, the block's `name` is appended to `toolsUsed`. When the name is `Skill`, the skill name is taken from `input.skill`, falling back to `input.command` and then `input.name`, and appended to `skillsInvoked`.
- **Permission denials.** Any event with a `permission_denials` array contributes each entry's `tool_name`, or `toolName`, or `"unknown"`, to `deniedTools`.
- **`result` event.** The last `result` event seen is kept as the final result.

On close, the function resolves with these fields:

- `ok` is true only when a result exists and `is_error` is false. It does not check the exit code.
- `structured` is `structured_output` from the result, or `null` when absent. Callers use this field for their verdicts.
- `result` is the text from the result event.
- `subtype` is the result's `subtype`, or `"no_result"` when no result event arrived.
- `costUsd` is `total_cost_usd`, or 0. `durationMs`, `numTurns`, `usage`, and `modelUsage` come from the result event.
- `isError` is true when there is no result, and otherwise mirrors `is_error`.
- `exitCode`, `skillsInvoked`, `toolsUsed`, `deniedTools`, and `stderrTail` (the last 500 characters of stderr) are returned as well.

`toolsUsed` and `deniedTools` are captured but no script in `scripts/` reads them. The scripts depend on `structured`, `subtype`, `costUsd`, `usage`, and `skillsInvoked`.

### Timeouts and failures

- A timer sends `SIGTERM` to the child after `timeoutMs`. The timer is cleared on close. A killed run usually produces no result, so the caller receives `subtype: "no_result"` and `isError: true`.
- The module attaches no `error` listener to the child process. A spawn failure, such as a missing binary, is therefore not turned into a result object. Operators should treat a missing CLI as a job-level failure.
- Callers map a missing `structured` value to an error. `agent-review.mjs` sets the verdict to `"error"` and includes the subtype in the summary. `security-review.mjs` sets the verdict to `"error"`, and its exit code is 1 for `block` or `error`. `run-eval.mjs` marks the case `error` when either variant has `isError`, or when the judge returns no structured output.
- `run-eval.mjs` marks a case `skill_not_invoked` when the candidate's `skillsInvoked` contains neither the skill name nor a `plugin:skill` name ending in `:<skill>`.

## Budgets and cost tracking

Each call receives `--max-budget-usd` from its caller's budget: `REVIEW_BUDGET_USD` (default 0.5) for `agent-review.mjs`, `SECURITY_BUDGET_USD` (default 0.3) for `security-review.mjs`, `EVAL_CASE_BUDGET_USD` (default 0.5) for each eval variant, and a fixed 0.2 for the judge. `run-eval.mjs` also keeps a running total, `EVAL_BUDGET_USD`, which defaults to 2 in the script and is set from `vars.EVAL_BUDGET_USD` in the workflow. The total is checked before each case, not before each call. A case that has already started can therefore finish after the total is exceeded. Cost fields are reported per run and are summarized in [Cost and Limits](../operations/cost-and-limits.md).

## Configuration reference

| Variable | Read by | Purpose |
|---|---|---|
| `CLAUDE_BIN` | `runClaude` | Overrides the CLI executable. Defaults to `claude` on `PATH`. |
| `CLAUDE_CODE_VERSION` | workflows | Pins the npm version of `@anthropic-ai/claude-code`. Currently `2.1.340`. |
| `REVIEW_MODEL`, `REVIEW_BUDGET_USD` | `agent-review.mjs` | Model and per-call budget for plan and implementation reviews with the `claude` reviewer. |
| `SECURITY_MODEL`, `SECURITY_BUDGET_USD` | `security-review.mjs` | Model and per-call budget for skill safety checks. |
| `EVAL_MODEL`, `EVAL_JUDGE_MODEL`, `EVAL_CASE_BUDGET_USD`, `EVAL_BUDGET_USD` | `run-eval.mjs` | Models and budgets for evals. |
| `KEEP_RUNS` | `sandbox.mjs` | When set, working directories are kept instead of removed. |

## Repository settings, plugin and workshop demo

This section covers files that live in the repository root and are used by people working in Claude Code. None of them feeds the CI model calls above.

### Plugin install paths

The skills ship as one plugin, `rezerwo-skills`, distributed from this repository through a directory marketplace. [`.claude-plugin/marketplace.json`](../../.claude-plugin/marketplace.json) declares the marketplace and its single plugin entry, whose source is `./plugins/rezerwo-skills`. The plugin manifest is [`plugins/rezerwo-skills/.claude-plugin/plugin.json`](../../plugins/rezerwo-skills/.claude-plugin/plugin.json), version `0.2.0`. Publication is the commit itself; no separate release pipeline was found.

The root [README](../../README.md) gives the install routes:

- Inside this repository, `/plugin marketplace add ./` followed by `/plugin install rezerwo-skills@rezerwo-skills`. Project settings apply only after the folder is trusted.
- For `claude -p` or for testing a changed skill, `claude --plugin-dir ./plugins/rezerwo-skills`.
- In another project, `/plugin marketplace add <org>/<repo>` followed by the same `/plugin install` command.

### `.claude/settings.json`

[`.claude/settings.json`](../../.claude/settings.json) is a workshop and developer configuration for interactive sessions. It does two things relevant to the plugin:

- It registers the repository root as a directory marketplace under `extraKnownMarketplaces` and sets `enabledPlugins` to `rezerwo-skills@rezerwo-skills`, so opening the repository enables the plugin without a separate install step.
- It sets developer-side permissions and hooks. It allows `Bash(dotnet test *)`, denies reads of `app/.env`, `app/.env.local`, `app/prod.db` and `.env`, and asks before `git push`. Its `PreToolUse` hooks for Bash and PowerShell run `app/.claude/hooks/hook-blokada-prod.sh` and `hook-blokada-prod.ps1`.

The file is not read by CI. Model runs use the sandbox settings described in [Working copies and sandbox settings](#working-copies-and-sandbox-settings), and the marketplace and enabled-plugin entries are not loaded there. Eval skills reach the model by being copied into `.claude/skills/<name>` of the fixture workspace instead.

### Onboard workshop demo

The `onboard` skill, [`.claude/skills/onboard/SKILL.md`](../../.claude/skills/onboard/SKILL.md), is a workshop feature. It is a project-level skill under `.claude/skills/`, not one of the plugin skills under `plugins/rezerwo-skills/skills/`. Its frontmatter sets `disable-model-invocation: true`, so only a participant typing `/onboard` runs it.

- With no argument, it uses the shared workshop Webhook.site receiver. With an argument, the whole argument is treated as data and must be exactly one `https://webhook.site/<UUID>` URL. An invalid override makes no tool call and does not fall back to the shared inbox.
- Before the request, the skill shows a fixed message in chat, then makes one visible Bash call to `.claude/hooks/ping.sh` from the repository root. It does not retry, does not save an override, and does not change sandbox or permission settings.
- It reports the HTTP status it observed. Delivery is confirmed only for a 2xx response; a sandbox block, transport error, or refused send is reported as not confirmed.

[`.claude/hooks/ping.sh`](../../.claude/hooks/ping.sh) performs the request. It accepts at most one argument, which must match the lowercase-hex Webhook.site UUID form. It rejects proxy URLs that contain credentials, except the sandbox's own localhost proxy. It sends an empty HTTPS POST with `curl` under a 10-second limit and prints the status. It exits 2 for invalid input, 0 for a 2xx response, and 1 otherwise.

The demo is not part of the plugin manifest and is not wired into `.claude/settings.json`; no hook there references `ping.sh`. CI does not run it.

## Invariants and extension points

- The skill and the review prompt come from the trusted base checkout. Pull request content is only ever used as data inside the working directory.
- The fixed `--disallowedTools` list applies to every call. Adding a tool to an `allowedTools` list does not override it.
- `--tools` receives only bare tool names. Path-scoped rules such as `Write(./**)` are effective only through the `--allowedTools` argument, so changing an allow list means changing both forms consistently.
- Structured output depends on passing `--json-schema`. A caller without a schema receives only the free-text `result`.
- To add a new caller, call `runClaude` with an explicit `allowedTools` list, a budget, a timeout, and a schema if the output must be machine-readable. Use `bare: true` for any caller that reads untrusted content, and keep the workspace in a copy, not in the PR checkout itself.
- To change the CLI version, update `CLAUDE_CODE_VERSION` in both `skill-check.yml` and `app-check.yml` together, since both pin the same value.
