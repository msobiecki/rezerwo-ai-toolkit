---
type: integration
title: GitHub Copilot CLI as second app reviewer
description: How app-check runs the GitHub Copilot CLI as the openai reviewer through runCopilot, covering the 1.0.124 install pin, COPILOT_GITHUB_TOKEN, restricted invocation flags, the credit cap and usage file, the tolerant verdict parser, and the skipped verdict when the token is missing.
tags: [github-copilot, copilot-cli, app-check, ci, sandbox, review-agent, github-actions]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-10T11:41:11.571Z
sources:
  - id: openwiki-source-a93685e987641a3295111897
    resource: repo://.github/workflows/app-check.yml
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-1a872303f53ca78be688cd17
    resource: repo://schemas/review-verdict.json
  - id: openwiki-source-dc1e0c2496af73906d0b3e46
    resource: repo://scripts/agent-review.mjs
  - id: openwiki-source-6577694b83871957502f3e7b
    resource: repo://scripts/lib/copilot-review.mjs
  - id: openwiki-source-5f65992c08f424363e48d3b7
    resource: repo://scripts/lib/sandbox.mjs
  - id: openwiki-source-17d9a76366a5488b12305668
    resource: repo://test/ci-scripts.test.mjs
generated: { by: "openwiki/0.9.0", at: "2026-12-10T11:41:11.571Z" }
---

# GitHub Copilot CLI as second app reviewer

`app-check` reviews each changed plan or app diff with two independent reviewers. The `review` job is a matrix over `reviewer: [claude, openai]`, so the `openai` leg runs the GitHub Copilot CLI with an OpenAI model. The leg is wired in [`app-check.yml`](../../.github/workflows/app-check.yml), dispatched by `review()` in [`scripts/agent-review.mjs`](../../scripts/agent-review.mjs), and executed by `runCopilot` in [`scripts/lib/copilot-review.mjs`](../../scripts/lib/copilot-review.mjs). The Claude leg is described in [Claude Code CLI integration](claude-code-cli.md); the shared review flow is in [Review agent runtime](../architecture/review-agent-runtime.md).

Both reviewers receive the same skill text, the same verdict schema, and a read-only copy of the PR. Copilot differs in its launch flags, its credit accounting, and its output parsing, which is the subject of this page.

## Install pin and token

- The `openai` leg installs the CLI with `npm i -g --no-audit --no-fund @github/copilot@1.0.124`. The version is written inline in the step, not read from an env variable like the Claude pin `CLAUDE_CODE_VERSION`. The install step is conditioned only on `matrix.reviewer == 'openai'`; it runs even when the review will be skipped for a missing token.
- The token is the repository secret `COPILOT_GITHUB_TOKEN`. The workflow passes it only to the `openai` leg (`matrix.reviewer == 'openai' && secrets.COPILOT_GITHUB_TOKEN || ''`). According to the [README](../../README.md), it must be a fine-grained personal access token of an account that has Copilot, with the **Copilot Requests** permission.
- The model comes from `REVIEW_MODEL_2`, defaulting to `gpt-5.3-codex`. The labels `model:gpt-5.3-codex` and `model:gpt-5.4` override it only when exactly one of them applies to the PR; see [`review-models.mjs`](../../scripts/lib/review-models.mjs).

## Skipped verdict without a token

`agent-review.mjs` sets `skip = reviewer === "openai" && !token` once at startup. When it is true, `review()` returns before a workspace is prepared and before the CLI starts. The result is an artifact with:

- `verdict: "skipped"` and `summary: "skipped: missing COPILOT_GITHUB_TOKEN"`;
- empty `findings` and `findingsBySeverity`, `durationMs: 0`, `numTurns: 0`, and zero token counts.

The console prints the same summary line for the skipped target. The skip is not treated as a failed review: the artifact is still uploaded as `<kind>-openai-review`, and the Claude leg of the same kind is unaffected. For the `impl` kind the diff is not computed when skipping.

## Workspace and prompt

`review()` calls `prepareWorkspace`, which copies the PR checkout into a fresh directory under the work root. The copy skips `.git`, `node_modules`, `.claude`, `.github`, `.copilot`, `.mcp.json`, `.env` and `.env.*` files, and symbolic links. For `impl` reviews, `changes.diff` is written into the copy, and the diff excludes `.env` files and is truncated at 150 000 characters. The copy is removed in `finally`.

`runCopilot` receives no `denyRules` list. The `.claude/settings.json` that `writeAgentSettings` writes into the copy is a Claude Code file; for Copilot the protection comes from the launch flags and the environment described below.

The prompt is a single `-p` argument. Unlike the Claude path, the skill and CI instructions are not placed in a system-prompt file; `reviewInstructions` concatenates the skill body from the base checkout with `prompts/agent-review-ci.md`, and `runCopilot` appends the task prompt and the instruction `Return only JSON matching this schema:` followed by the schema from [`schemas/review-verdict.json`](../../schemas/review-verdict.json).

## Invocation flags

`runCopilot` runs `copilot` through `execFile` with `cwd` set to the copy, a 600-second timeout (`TIMEOUT_MS` in `agent-review.mjs`), `SIGKILL` on timeout, and a 1 MiB stdout buffer. The flags that matter for safety and cost are:

| Flag | Effect |
|---|---|
| `--available-tools view grep glob` | Only these tools exist for the session. |
| `--allow-tool=read` | Permits the read tool. |
| `--deny-tool shell write` | Shell and file writes are denied. |
| `--deny-url=*` | All URLs are denied. |
| `--no-auto-update` | The CLI does not update itself during the run. |
| `--sync-session=off` | Session data is not synced. |
| `--disallow-temp-dir` | The CLI may not use a temporary directory. |
| `--disable-builtin-mcps`, `--no-custom-instructions` | No built-in MCP servers and no repository custom instructions. |
| `--trust-folder` | The copy directory is trusted as the working folder. |
| `--no-ask-user`, `--silent`, `--stream off` | Non-interactive plain output with no questions. |
| `--max-ai-credits N` | The credit cap; see below. |
| `--usage-output-file` | Where the CLI writes its usage JSON. |

The child process does not inherit the CI environment. Its `env` is replaced by a minimal set: `PATH`, `HOME` and `COPILOT_HOME` pointing at a fresh `copilot-*` directory under the work root, `COPILOT_GITHUB_TOKEN`, `COPILOT_ALLOW_PROCESS_SPAWN=0`, `COPILOT_DISABLE_LOGIN_SHELL_ENV=1`, and `CI=true`. The per-run home directory is deleted in `finally`, together with its usage file.

```mermaid
sequenceDiagram
  participant AR as agent-review
  participant RC as runCopilot
  participant CP as copilot CLI
  AR->>AR: skip when openai and no token
  AR->>RC: prompt, instructions, schema, token, copy
  RC->>RC: check REVIEW_COPILOT_MAX_CREDITS
  RC->>CP: execFile with restricted flags and minimal env
  CP-->>RC: stdout and usage file
  RC->>RC: parse last valid verdict
  RC->>RC: read usage then remove home directory
  RC-->>AR: structured verdict or subtype, cost fields
```

Caption: the Copilot leg from skip check to result; the CLI call is the only step that spends credits.

## Credit cap and usage

- `REVIEW_COPILOT_MAX_CREDITS` is set by the workflow from `vars.REVIEW_COPILOT_MAX_CREDITS` with a default of `1`. `runCopilot` parses it with `Number` and, if the value is not a finite number greater than zero, does not start the CLI. The subtype is `REVIEW_COPILOT_MAX_CREDITS musi być dodatni` ("must be positive").
- The value is passed to the CLI as `--max-ai-credits`. The README describes the Copilot session limit as one AI credit by default and no autopilot run.
- After the call, `runCopilot` reads `usage.json` even if the CLI failed. A missing file or invalid JSON is tolerated; other read errors are rethrown. `totalPremiumRequestCost` becomes `premiumRequests`; `totalAiCredits`, or `totalNanoAiu / 1e9` when that field is absent, becomes `aiCredits`. When neither is present the value is `null`.
- `costUsd` is always `null` for Copilot, because the CLI reports credits rather than dollars. `numTurns` is 1 once the CLI returned or a usage file was read. The report and Langfuse therefore show Copilot cost as premium requests or AI credits; see [Cost and limits](../operations/cost-and-limits.md) and [Verdicts and metrics](../concepts/verdicts-and-metrics.md).

## Output parsing

Copilot output is free text, so `parseCopilotVerdict` does not require the whole stdout to be JSON. It works in two steps.

1. `jsonObjects` scans every `{` in the text. From each one it walks forward tracking string state, escapes and brace depth. A balanced span is parsed with `JSON.parse`; on success the scan resumes after that span, and on failure it tries the next `{`. Raw newlines inside strings are replaced with spaces (carriage returns are dropped), because the CLI hard-wraps long lines. Braces inside strings do not affect depth.
2. The candidates are tried from last to first, and the first one that passes `normalizeVerdict` is returned. A trailing valid verdict therefore wins over earlier JSON in the prose.

`normalizeVerdict` applies the schema rules and normalizes values:

- the candidate must be a non-array object with a string `summary` and an array `findings`;
- `verdict` is trimmed and lowercased and must be one of `approve`, `changes` or `reject`;
- each finding's `severity` is trimmed and lowercased and must be `critical`, `major` or `minor`, and `issue` must be a string; one invalid finding rejects the whole candidate;
- a non-string `where` becomes `null`, and extra keys are dropped;
- findings beyond the schema's `maxItems` of 15 are cut off.

If no candidate passes, `runCopilot` returns no structured verdict with the subtype `Copilot nie zwrócił poprawnego werdyktu JSON` ("Copilot did not return a valid JSON verdict"), and logs the first 2000 characters of stdout. The artifact then has `verdict: "error"` and a summary of the form `Review nie zwróciło werdyktu (<subtype>)`.

A non-zero exit, a spawn failure, or a timeout skips parsing entirely, even if stdout already contains JSON. A timeout sets the subtype `limit czasu` ("time limit"); other failures keep the default `błąd Copilot CLI` ("Copilot CLI error"), and the exit code and first 2000 characters of stderr are logged.

Parser behavior is covered by the test `Copilot: akceptuje blok JSON i odrzuca odpowiedź spoza schematu` in [`test/ci-scripts.test.mjs`](../../test/ci-scripts.test.mjs): a fenced block, rejection of an unknown severity, prose with braces and mixed-case values, and a verdict whose strings are hard-wrapped.

## Failure summary

| Condition | Result |
|---|---|
| openai leg, `COPILOT_GITHUB_TOKEN` empty | `skipped`, no CLI run |
| `REVIEW_COPILOT_MAX_CREDITS` zero, negative or not a number | `error`, no CLI run |
| CLI exits non-zero or fails to start | `error`, stderr logged |
| CLI exceeds 600 seconds | `error` with subtype `limit czasu` |
| Output has no valid verdict object | `error`, stdout logged |
| Valid verdict | its verdict, summary and findings, plus premium requests or AI credits |

Verdict vocabulary and the finding severities are described in [Verdicts and metrics](../concepts/verdicts-and-metrics.md). The trust model behind running an agent on a PR-derived copy is in [Trust boundaries](../concepts/trust-boundaries.md).
