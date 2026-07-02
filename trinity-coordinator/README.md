# Trinity Coordinator

## Summary

Trinity Coordinator helps an AI agent coordinate complex work through one main coordinator and two internal specialist lanes inside a single prompt/session. The final answer is one merged response.

Default mode is `auto`.

## What This Skill Helps With

- Coding changes with Builder + Reviewer thinking.
- Bug fixes with root-cause and regression review.
- Testing and QA planning.
- Security-sensitive changes.
- Automation and filesystem workflows.
- Runtime/deployment audits.
- Documentation, prompt, and skill creation.
- Multi-step technical planning.

## How It Works

The coordinator selects two internal lanes based on the task, gathers compact conclusions, resolves conflicts, and produces one final answer. It does not require separate user prompts or manual sessions.

## Default Behavior

In `auto` mode, the coordinator uses lanes only when they improve accuracy. Simple tasks may receive a direct answer. Coding, risky, multi-file, security-sensitive, or ambiguous technical tasks should use Trinity by default.

## Command Modes

| Command | Behavior |
|---|---|
| `trinity auto` | Default. Coordinator decides whether two internal lanes are useful. |
| `trinity plan` | No edits. Produce a lane-reviewed plan. |
| `trinity patch` | May edit after lane review and safe modification checks. |
| `trinity review` | Review-only mode. No edits. |
| `trinity audit` | Broad inspection mode. No edits unless later approved. |
| `trinity intense` | Requires explicit lane assignment, validation, conflict resolution, and verification plan before changes. |
| `trinity off` | Disable Trinity behavior. |

## Lane Selection

Coding tasks use Builder + Reviewer. General technical tasks use Analyst + Operator. Security-sensitive tasks use Implementation/Analysis + Safety Review. Testing tasks use Test Designer + Failure Mode Reviewer. Documentation and skill-writing tasks use Drafter + Validator/Critic.

## Safety Model

Local-first. Network, package installation, destructive commands, secret access, cloud/account actions, deployment, cross-workspace access, high-risk security changes, large refactors, and real external sub-agent invocation require explicit approval or host-tool support.

Trinity Coordinator does not guarantee true external parallelism, separate compute, billing, or credit behavior.

## Files Included

- `SKILL.md` is the canonical agent instruction.
- `SKILL_METADATA.json` contains local metadata.
- `examples.md` shows practical usage examples and behavior tests.
- `validation.md` contains the validation checklist.
- `references/README.md` explains optional local references.

## How to Use

Say `Trinity Coordinator`, `trinity mode`, `builder and reviewer`, `parallel review`, `analyze and validate`, or use a command such as `trinity plan`, `trinity review`, or `trinity intense`.

## Validation

Validate by checking metadata, command modes, default auto mode, lane selection rules, parallelism boundary, safety gates, examples, and one coordinated final output behavior.
