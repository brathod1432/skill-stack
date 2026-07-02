# Agent Workflow Engineer

## Summary

Agent workflow design for developers covering agent instructions, task decomposition, tool boundaries, prompt structure, review loops, context control, safety gates, and validation.

## What This Skill Helps With

- agent instruction design.
- task decomposition.
- tool boundary design.
- review loops.
- workflow validation.

## Typical Use Cases

- designing coding-agent instructions.
- decomposing developer tasks for agents.
- defining tool permissions and safety gates.
- creating review loops or local evaluations.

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
