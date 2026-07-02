# Runtime Parity Engineer

## Summary

Runtime Parity Engineer helps developers and AI coding agents align a local dev VM, devcontainer, project workspace, or automation environment with a target deployment runtime. It reduces "works locally but breaks after deploy" failures by auditing versions, dependencies, environment variables, startup commands, ports, host binding, health checks, filesystem assumptions, Docker/devcontainer files, CI config, and smoke checks.

Default mode is `audit`.

## What This Skill Helps With

- Runtime parity audits.
- Dev VM alignment.
- Deployment readiness review.
- Environment variable documentation.
- Startup command review.
- Port and health check review.
- Dependency declaration inspection.
- Docker and devcontainer review.
- Local smoke test planning.

## Typical Use Cases

- Preparing a project for KaaS or another hosted runtime.
- Matching local development behavior to deployment behavior.
- Debugging CI/runtime mismatches.
- Reviewing Dockerfile, compose, or devcontainer assumptions.
- Finding missing `.env.example` entries.
- Checking app startup, port, and health-check readiness.

## Command Modes

| Command | Behavior |
|---|---|
| `runtime-parity audit` | Default. Inspect and report gaps without editing. |
| `runtime-parity plan` | Produce a minimal alignment plan and exact files that would change. |
| `runtime-parity patch` | Apply small approved changes. |
| `runtime-parity verify` | Run or describe local readiness checks. |
| `runtime-parity intense` | Complete pre-edit runtime parity validation before editing. |

## Runtime Profile

The skill looks for runtime requirements in repository files first. If the target runtime is not documented, it can propose a local `runtime-profile.md` containing target runtime, language versions, package managers, build/start commands, env vars, port, health check, writable paths, external services, and verification commands.

The skill is platform-neutral. It can help with KaaS readiness, but it does not assume KaaS-specific behavior unless the repository or user provides those details.

## Safety Model

Local-first. No network access, package installation, secret reads, cloud/hosted runtime changes, deployment actions, destructive commands, CI secret changes, or cross-workspace file access without explicit approval.

## Files Included

- `SKILL.md` is the canonical agent instruction.
- `SKILL_METADATA.json` contains local metadata.
- `examples.md` shows practical usage examples.
- `validation.md` contains the validation checklist.
- `references/README.md` explains optional local references.

## How to Use

Use this skill when preparing a project for a hosted runtime, aligning a dev VM with deployment, or investigating why a project works locally but fails after deployment. Say `runtime-parity audit`, `runtime-parity plan`, `runtime-parity patch`, `runtime-parity verify`, or `runtime-parity intense`.

## Validation

Validate by checking required files, metadata alignment, default audit mode, local-first safety gates, runtime profile coverage, dependency policy, environment variable policy, port/startup policy, filesystem policy, Docker/devcontainer policy, and CI/hosted runtime policy.
