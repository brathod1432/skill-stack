# Skill Auditor

## Summary

Skill validation and auditing covering static skill inspection, metadata consistency, safety review, local-first checks, trigger quality, references, and final PASS/PASS WITH NOTES/NEEDS FIX/BLOCKED verdict.

## What This Skill Helps With

- static skill inspection.
- metadata validation.
- safety review.
- trigger quality review.
- verdict reporting.

## Typical Use Cases

- auditing an AI skill directory.
- checking metadata and frontmatter.
- reviewing local-first safety rules.
- validating examples, references, and trigger quality.

## Safety Model

This skill is local-first. Network access, package installation, destructive commands, cross-workspace file access, credential handling, browser profile access, account actions, and production-impacting changes require explicit user approval.

## Files Included

- `SKILL.md` is the canonical agent instruction.
- `SKILL_METADATA.json` contains local metadata.
- `examples.md` shows practical usage examples.
- `validation.md` contains a skill-specific validation checklist.
- `references/README.md` explains optional local references.

## How to Use

Open `SKILL.md` and provide it to any AI coding agent when the task matches the trigger description. Use `examples.md` for calibration and `validation.md` for readiness checks.

## Validation

Validate by checking structure, metadata consistency, local-first safety gates, workflow depth, practical examples, and final output quality.
