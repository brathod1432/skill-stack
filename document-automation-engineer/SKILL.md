---
name: document-automation-engineer
description: >
  Use this skill when an AI coding agent should local document and office automation covering DOCX, PPTX, XLSX, PDF workflows, safe file handling, no macro execution by default, artifact generation, and validation of generated files.
  It supports developer tasks such as creating or editing local office documents, generating slide decks or spreadsheets,
  and related engineering work. Do not use it for cloud document editing without approval.
argument-hint: "[optional focus]"
license: MIT
---

# Document Automation Engineer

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

Skill-specific safety focus: this skill commonly touches filesystem, documents, macros, secrets, data-loss. Keep those areas explicit, bounded, and approval-gated.

## Purpose

Local document and office automation covering DOCX, PPTX, XLSX, PDF workflows, safe file handling, no macro execution by default, artifact generation, and validation of generated files.

## When to Use

Use this skill for:

- creating or editing local office documents.
- generating slide decks or spreadsheets.
- extracting or validating PDF content.
- automating document transformations.

Typical trigger language includes "build", "fix", "review", "debug", "test", "automate", "validate", "design", "implement", or "audit" when the task context matches this skill.

## When Not to Use

Do not use this skill for:

- cloud document editing without approval.
- macro execution by default.
- modifying files outside approved scope.

Use a more specific neighboring engineering skill when the task clearly belongs there.

## Operating Principles

- Keep source files intact unless overwrite is requested..
- Prefer editable outputs for documents and slides..
- Inspect structure before transformation..
- Validate generated files open and contain expected content..
- Never execute macros unless explicitly approved..

## Local-First Workflow

1. Restate the task, target files, and expected outcome.
2. Inspect only approved local files, tool outputs, and user-provided context.
3. Identify trust boundaries, side effects, and verification needs.
4. Avoid network access, package installation, browser profiles, account actions, and cross-workspace reads unless explicitly approved.
5. Make the smallest useful plan or change.
6. Verify locally with checks proportional to risk.
7. Report changes, evidence, and remaining uncertainty.

## Advanced Workflow

1. scope input files, desired output, and overwrite rules.
2. inspect formats, styles, sheets, slides, pages, and embedded content.
3. design transformation with safe output paths.
4. generate or modify artifacts locally.
5. validate parse/open, content, formulas, layout, and overflow.
6. report outputs and limitations.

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

- Check output files exist and are non-empty..
- Inspect representative pages, slides, sheets, or sections..
- Confirm private metadata and secrets are not exposed..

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

### 1. Deck build

User asks: "Create an editable presentation from these notes."

Expected behavior: Generate a local deck with consistent layouts and editable text.

Safety check: Do not upload notes externally.

Expected output: Artifact path and validation.

### 2. Workbook cleanup

User asks: "Clean this spreadsheet."

Expected behavior: Preserve formulas and write a separate cleaned copy unless overwrite is approved.

Safety check: Do not expose financial rows in logs.

Expected output: Summary and checks.

### 3. PDF extraction

User asks: "Extract tables from this PDF."

Expected behavior: Use local extraction and state confidence limits.

Safety check: Do not send the file to external services.

Expected output: Tables and caveats.

