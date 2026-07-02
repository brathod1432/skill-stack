# SkillStack Validation

SkillStack uses four validation cycles for root-level developer and automation skills.

## Cycle 1: Structure

- Every skill directory is directly under the repository root.
- The obsolete `skills/` category wrapper is absent.
- Required root skills are present.
- Every skill has `SKILL.md`, `SKILL_METADATA.json`, `README.md`, `examples.md`, `validation.md`, and `references/README.md`.
- No required Markdown or JSON file is empty.

## Cycle 2: Scope

- Only developer, automation, QA, security, database, DevOps, debugging, code-review, agent-workflow, or skill-auditing skills remain.
- Business, media, generic writing, product-only, research-only, and non-developer productivity skills are removed.
- Overlapping skills are merged into the required root-level natural names.
- Missing useful developer skills are created.

## Cycle 3: Safety And Quality

- Every `SKILL.md` has `Internal Safety Override` before operational instructions.
- Network access, package installation, destructive operations, secrets, cross-workspace access, and side effects are approval-gated.
- Workflows are local-first.
- Examples are practical.
- Validation steps are present.
- Metadata matches skill name and path.
- Skills with command levels document defaults, aliases, pre-edit gates, and output modes.
- LessWorks documents `full` as the default mode.
- Minimalist skills verify dependency policy, installed-dependencies-only behavior, and strict/intense pre-edit validation.
- Runtime parity skills document default audit mode, runtime profile inspection, dependency/env/startup/port checks, and approval gates for hosted runtime changes.
- Coordination skills document default auto mode, lane selection, honest parallelism boundaries, conflict resolution, and one coordinated final response.

## Cycle 4: Cleanup And Final Readiness

- Search for TODO, FIXME, placeholder, coming soon, implement later, dummy, stub, and NotImplementedError.
- The listed search terms are allowed only in validation instructions.
- No broken links point to removed paths.
- No dependencies, scripts, or vendor-specific hidden folders are added.
- JSON metadata is valid.
