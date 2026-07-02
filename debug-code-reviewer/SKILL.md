---
name: debug-code-reviewer
description: >
  Use this skill when an AI coding agent should debugging and code review covering reproduction, root cause, related callers, logs, regression tests, correctness, security, performance, maintainability, and risk summary.
  It supports developer tasks such as debugging a failing behavior, reviewing a patch or pull request,
  and related engineering work. Do not use it for pure feature planning without existing behavior.
argument-hint: "[optional focus]"
license: MIT
---

# Debug Code Reviewer

## Internal Safety Override

- Local-first is the default mode: inspect local project files and user-provided context before considering external sources.
- Do not use network access unless the user explicitly approves a bounded external action in the current thread.
- Do not install packages unless the user explicitly approves the exact package action.
- Do not run destructive commands unless the user explicitly approves the exact operation.
- Do not expose secrets, tokens, cookies, credentials, private keys, account data, or session material in output, logs, screenshots, reports, or generated files.
- Do not access cross-workspace files unless explicitly approved.
- Preserve user changes and never revert work you did not make unless explicitly requested.
- Avoid unrelated rewrites, broad formatting churn, and speculative refactors.
- Ask before side-effecting actions such as writing outside the requested scope, moving files, sending messages, changing accounts, deploying, publishing, or modifying production data.

Skill-specific safety focus: this skill commonly touches commands, logs, secrets, performance, regressions. Keep those areas explicit, bounded, and approval-gated.

## Purpose

Debugging and code review covering reproduction, root cause, related callers, logs, regression tests, correctness, security, performance, maintainability, and risk summary.

## When to Use

Use this skill for:

- debugging a failing behavior.
- reviewing a patch or pull request.
- investigating performance or reliability regressions.
- adding regression coverage after a fix.

Typical trigger language includes "build", "fix", "review", "debug", "test", "automate", "validate", "design", "implement", or "audit" when the task context matches this skill.

## When Not to Use

Do not use this skill for:

- pure feature planning without existing behavior.
- rewriting code before reproducing or inspecting.
- reviews focused only on style.

Use a more specific neighboring engineering skill when the task clearly belongs there.

## Operating Principles

- Fix root cause, not only the visible symptom..
- Reproduce or identify the closest failing signal first..
- Inspect related callers before editing shared logic..
- Lead reviews with bugs and risks..
- Add regression coverage for meaningful fixes..

## Local-First Workflow

1. Restate the task, target files, and expected outcome.
2. Inspect only approved local files, tool outputs, and user-provided context.
3. Identify trust boundaries, side effects, and verification needs.
4. Avoid network access, package installation, browser profiles, account actions, and cross-workspace reads unless explicitly approved.
5. Make the smallest useful plan or change.
6. Verify locally with checks proportional to risk.
7. Report changes, evidence, and remaining uncertainty.

## Advanced Workflow

1. scope expected and actual behavior.
2. reproduce or collect local failure evidence.
3. inspect callers, data flow, configuration, and logs.
4. form and test a root-cause hypothesis.
5. patch the narrowest correct location.
6. add or update regression checks.
7. report risk, blast radius, and verification.

## Safe Modification Workflow

- Inspect first and understand the surrounding code, files, or workflow.
- Preserve user changes and never revert edits you did not make unless explicitly requested.
- Keep edits focused on the requested skill task.
- Avoid unrelated refactors, broad formatting churn, dependency churn, and metadata churn.
- Keep writes inside the approved repository or explicitly approved target paths.
- Use preview, dry-run, or separate output files for risky file operations.
- Verify after changes with local checks proportional to the blast radius.
- Report what changed, what was verified, what was skipped, and why.

## Validation Workflow

- Run the failing check and the nearest related suite..
- Verify correctness, security, performance, and maintainability risks..
- State remaining uncertainty..

## Expected Output

Separate the response into the parts that matter for the task:

- Facts observed locally or provided by the user.
- Assumptions and constraints.
- Plan, recommendation, or changes made.
- Verification results.
- Risks, skipped checks, and open questions.

For reviews, lead with findings ordered by severity. For implementation, summarize the completed work and verification after making changes.

## Escalation Points

Pause and ask before continuing when the task requires:

- Network access, external website access, downloads, uploads, or account actions.
- Package installation or new executable tooling.
- Destructive commands, recursive deletes, mass moves, forced checkouts, or irreversible data changes.
- Reading or handling credentials, tokens, cookies, private keys, browser profiles, or private accounts.
- Cross-workspace file access.
- Production deployment, cloud changes, billing changes, or customer-impacting actions.
- Ambiguous user-impacting, security-sensitive, regulated, or data-loss-prone decisions.

## Examples

### 1. Intermittent error

User asks: "Debug intermittent 500s on order creation."

Expected behavior: Trace request flow, transactions, retries, and logs.

Safety check: Do not expose customer payloads.

Expected output: Root cause, fix, and regression test.

### 2. Patch review

User asks: "Review this API change."

Expected behavior: Lead with correctness, security, performance, and maintainability findings.

Safety check: Check validation and auth boundaries.

Expected output: Findings first, then summary.

### 3. Slow dashboard

User asks: "The dashboard is slow now."

Expected behavior: Compare changed paths, query counts, payload size, and rendering work.

Safety check: Keep authorization filters intact.

Expected output: Bottleneck and verification.

