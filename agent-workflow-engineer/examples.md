# Examples: Agent Workflow Engineer

## Example: Coding agent prompt

User asks:
> Write instructions for an agent that fixes bugs.

Skill behavior:
- Define inspect-first workflow, tests, safety gates, and final reporting.

Safety check:
- No destructive commands by default.

Expected output:
- Agent instruction draft.

## Example: Tool permissions

User asks:
> Design tools for a local repo assistant.

Skill behavior:
- Specify tool purpose, inputs, outputs, and approval gates.

Safety check:
- No broad filesystem or network access by default.

Expected output:
- Tool contract table.

## Example: Review loop

User asks:
> Add a self-review loop to this workflow.

Skill behavior:
- Separate implementation from review and verification.

Safety check:
- Do not let review skip tests.

Expected output:
- Workflow steps and acceptance criteria.

## Example: Context control

User asks:
> Stop agents from reading irrelevant files.

Skill behavior:
- Define scope discovery and context limits.

Safety check:
- Cross-workspace access must be approved.

Expected output:
- Context policy.

## Example: Eval cases

User asks:
> Create local eval scenarios for a skill.

Skill behavior:
- Build realistic prompts and pass criteria.

Safety check:
- Do not upload prompts externally.

Expected output:
- Eval matrix and verdict rules.
