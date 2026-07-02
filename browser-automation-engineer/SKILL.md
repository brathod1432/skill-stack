---
name: browser-automation-engineer
description: >
  Use this skill when an AI coding agent should local browser automation guidance covering Playwright/CDP-style workflows, local-first inspection, screenshots and artifacts, approval before external sites, no credential extraction, and safe reversible actions.
  It supports developer tasks such as testing local web apps in a browser, debugging UI behavior with browser automation,
  and related engineering work. Do not use it for external website automation without approval.
argument-hint: "[optional focus]"
license: MIT
---

# Browser Automation Engineer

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

Skill-specific safety focus: this skill commonly touches browser, network, credentials, screenshots, account-actions. Keep those areas explicit, bounded, and approval-gated.

## Purpose

Local browser automation guidance covering Playwright/CDP-style workflows, local-first inspection, screenshots and artifacts, approval before external sites, no credential extraction, and safe reversible actions.

## When to Use

Use this skill for:

- testing local web apps in a browser.
- debugging UI behavior with browser automation.
- capturing safe screenshots or traces.
- reviewing browser automation scripts.

Typical trigger language includes "build", "fix", "review", "debug", "test", "automate", "validate", "design", "implement", or "audit" when the task context matches this skill.

## When Not to Use

Do not use this skill for:

- external website automation without approval.
- credential extraction or session harvesting.
- irreversible account actions.

Use a more specific neighboring engineering skill when the task clearly belongs there.

## Operating Principles

- Use local apps and test fixtures by default..
- Prefer stable selectors and user-observable behavior..
- Capture artifacts only when they do not expose secrets..
- Avoid interacting with private browser profiles..
- Keep actions reversible unless explicitly approved..

## Local-First Workflow

1. Restate the task, target files, and expected outcome.
2. Inspect only approved local files, tool outputs, and user-provided context.
3. Identify trust boundaries, side effects, and verification needs.
4. Avoid network access, package installation, browser profiles, account actions, and cross-workspace reads unless explicitly approved.
5. Make the smallest useful plan or change.
6. Verify locally with checks proportional to risk.
7. Report changes, evidence, and remaining uncertainty.

## Advanced Workflow

1. scope browser target, data, and allowed actions.
2. inspect local app state, routes, and test hooks.
3. design navigation, selectors, waits, and artifacts.
4. run or propose automation with bounded side effects.
5. verify screenshots, console errors, network failures, and accessibility signals.
6. report findings and artifact locations.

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

- Confirm target URL is approved..
- Check screenshots and traces for secrets before sharing..
- Verify automation does not depend on private sessions..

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

### 1. Local smoke test

User asks: "Use browser automation to check the signup page locally."

Expected behavior: Open the local app, exercise the flow, and inspect visible outcomes.

Safety check: Do not use real credentials.

Expected output: Steps, findings, and artifacts.

### 2. Screenshot check

User asks: "Capture screenshots of the dashboard states."

Expected behavior: Generate safe local screenshots for specified states.

Safety check: Review artifacts for sensitive data.

Expected output: Paths and viewport notes.

### 3. Console errors

User asks: "Find frontend errors during checkout."

Expected behavior: Observe console and network signals while reproducing locally.

Safety check: Do not submit real payment data.

Expected output: Root cause clues and next fix.

