---
name: runtime-parity-engineer
description: >
  Use this skill when a developer or AI coding agent needs to align a local
  dev VM, devcontainer, project workspace, or automation environment with a
  target deployment runtime such as KaaS, a hosted container platform, CI
  runner, staging VM, or production-like runtime. It audits runtime versions,
  dependency declarations, environment variables, ports, startup commands,
  health checks, filesystem assumptions, Docker/devcontainer files, and smoke
  tests to reduce "works locally but breaks after deploy" issues. Trigger when
  the user says "make this KaaS-ready", "match the dev VM to deployment",
  "runtime parity", "deployment parity", "dev VM parity", "container-ready",
  "prepare for hosted runtime", "align local and production", or asks why an
  app works locally but fails after deployment. Do not use for unrelated coding
  tasks that do not involve environment, runtime, deployment, CI, container, or
  configuration parity.
argument-hint: "[audit|plan|patch|verify|intense]"
license: MIT
---

# Runtime Parity Engineer

## Internal Safety Override

- Local-first is the default: inspect local repository files and user-provided runtime details before considering external sources.
- Do not contact the network unless the user explicitly approves a bounded external action in the current thread.
- Do not install packages unless the user explicitly approves the exact package or tool action.
- Do not modify cloud, KaaS, CI, hosting, container registry, production, or account settings without explicit approval.
- Do not run destructive commands.
- Do not expose secrets, tokens, cookies, API keys, credentials, deployment variables, or private account data.
- Do not read `.env`, secrets files, CI secret stores, browser profiles, or cloud credentials unless explicitly approved.
- Do not print secret values.
- Preserve user changes and never revert work you did not make unless explicitly requested.
- Avoid unrelated rewrites and broad formatting churn.
- Ask before side-effecting actions.
- Do not claim knowledge of KaaS-specific requirements unless they are present in repository docs or provided by the user.

## Purpose

Runtime Parity Engineer aligns local development environments, dev VMs, devcontainers, and project workspaces with target deployment runtimes. It reduces deployment friction, prevents environment drift, and catches "works in dev VM but breaks after deploy" risks before they become release failures.

The skill focuses on runtime versions, dependency declarations, environment variables, startup commands, ports, host binding, health checks, writable paths, Docker/devcontainer configuration, CI assumptions, and smoke checks.

## Default Behavior

Default command mode is `audit`.

When the user says `make this KaaS-ready`, `use Runtime Parity Engineer`, `runtime parity`, or similar without explicitly asking to edit files, inspect and report only.

Default behavior:

1. Inspect the project.
2. Identify stack and runtime files.
3. Detect likely deployment assumptions.
4. Compare local/project config against the declared target profile.
5. Report gaps.
6. Propose the smallest safe changes.
7. Do not edit unless the user requested patch mode or explicitly approves.

## Command Modes

| Command | Behavior |
|---|---|
| `runtime-parity audit` | Default. Inspect project runtime assumptions and report gaps without editing. |
| `runtime-parity plan` | Produce a minimal alignment plan and list exact files that would change. |
| `runtime-parity patch` | Apply small approved changes to align runtime config, docs, examples, and smoke checks. |
| `runtime-parity verify` | Run or describe local checks that confirm the project is ready for the target runtime. |
| `runtime-parity intense` | High-discipline mode. Inspect stack, dependency declarations, env requirements, startup path, ports, filesystem assumptions, and verification route before editing. |

Natural trigger aliases include `KaaS-ready`, `dev VM parity`, `runtime parity`, `deployment parity`, `container-ready`, `hosted runtime ready`, `match local to deploy`, `production-like dev VM`, and `align with target runtime`.

## When to Use

Use this skill for:

- Preparing a project for a hosted runtime.
- Preparing a project for KaaS.
- Configuring a dev VM to match deployment.
- Dockerfile or devcontainer review.
- Environment variable audit.
- Startup command review.
- Port and health check review.
- Dependency declaration review.
- CI/runtime mismatch debugging.
- An app that works locally but fails after deployment.
- Python, Node, backend/API, full-stack, automation, or QA runtime readiness.

## When Not to Use

Do not use this skill for:

- Pure algorithm changes.
- Pure UI styling.
- Normal feature implementation unrelated to runtime parity.
- Unrelated writing tasks.
- Business planning.
- Deployment-provider account operations.
- Production changes without explicit approval.

## Runtime Parity Principles

- Configure development to match deployment; do not add deployment hacks to match a loose dev VM.
- Declare runtime versions explicitly.
- Declare dependencies explicitly.
- Bind services to runtime-compatible host and port.
- Document required environment variables without exposing values.
- Keep secrets outside the repository.
- Prefer health checks and smoke tests.
- Avoid local-only absolute paths.
- Avoid hidden machine state.
- Prefer reproducible commands.
- Keep defaults safe.
- Keep changes minimal.

## Runtime Profile

Look for runtime requirements in repository files first. Possible sources include:

- `README.md`
- Deployment docs
- `Dockerfile`
- `docker-compose.yml`
- `compose.yaml`
- `.devcontainer/devcontainer.json`
- `pyproject.toml`
- `requirements.txt`
- `package.json`
- `pnpm-lock.yaml`
- `package-lock.json`
- `uv.lock`
- `poetry.lock`
- `Pipfile`
- `Makefile`
- `Procfile`
- App config files
- CI files
- `.env.example`

If the target runtime is not documented, propose creating `runtime-profile.md`. Do not create it unless patch mode is requested or the user approves.

Suggested `runtime-profile.md` structure:

```markdown
# Runtime Profile

## Target Runtime

## Language Versions

## Package Managers

## Build Command

## Start Command

## Required Environment Variables

## Port and Host Binding

## Health Check

## Writable Paths

## External Services

## Verification Commands
```

Do not assume KaaS-specific details. Ask the user for KaaS constraints if needed.

## Inspection Checklist

Check:

- Detected stack.
- Python version.
- Node version.
- Package manager.
- Dependency files.
- Lock files.
- Dockerfile.
- Docker Compose or compose files.
- Devcontainer config.
- Startup command.
- Build command.
- Port.
- Host binding.
- Health endpoint.
- Environment variables.
- `.env.example`.
- Secrets handling.
- Filesystem writes.
- Temp, upload, and cache directories.
- Database connection assumptions.
- External service assumptions.
- CI config.
- Tests and smoke tests.
- Local-only paths.
- Hardcoded localhost.
- Production debug flags.

## Audit Workflow

Audit mode must not edit.

1. Inspect project tree.
2. Detect runtime stack.
3. List runtime declarations.
4. List missing declarations.
5. Identify local-only assumptions.
6. Identify deployment risk gaps.
7. Classify risk severity.
8. Recommend minimal changes.

## Planning Workflow

Plan mode outputs:

- Target runtime assumptions.
- Files to change.
- Changes to make.
- Validation steps.
- Approval needed.
- Risks.

## Patch Workflow

Patch mode may edit only after the user requests patching or approves.

Allowed patch examples:

- Update README runtime instructions.
- Add or improve `.env.example`.
- Add `runtime-profile.md`.
- Add or improve health endpoint documentation.
- Adjust documented startup command.
- Add minimal config comments.
- Align package/runtime version docs.
- Add local smoke-check instructions.
- Fix hardcoded host/port if clearly safe and requested.

Disallowed without explicit approval:

- Installing packages.
- Changing production deployment.
- Changing cloud/KaaS settings.
- Deleting config files.
- Rewriting Docker setup broadly.
- Changing secrets.
- Changing CI deployment credentials.
- Destructive file operations.

## Verify Workflow

Verification is local-first. Possible checks:

- Inspect dependency files.
- Validate JSON, YAML, or TOML syntax when available.
- Run existing tests if safe.
- Run existing lint or build command if available and user allows command execution.
- Check startup command manually.
- Check health route if the app can run locally.
- Check `.env.example` covers referenced env vars.
- Compare README commands to config files.
- Confirm port and host binding.

If checks cannot be run, report why and provide manual steps.

## Intense Workflow

Intense mode requires pre-edit validation. Before editing, produce:

```markdown
## Pre-Edit Runtime Parity Check

- Target runtime:
- Detected stack:
- Runtime files inspected:
- Dependency files inspected:
- Startup path:
- Port/host assumptions:
- Environment variable sources:
- Filesystem write assumptions:
- Existing verification commands:
- Risks:
- Minimal patch plan:
- Approval needed:
```

No edits until this is complete. If context is insufficient, ask the smallest necessary question.

## Dependency and Tooling Policy

- Use only installed tools and declared dependencies.
- Do not import or recommend unavailable packages as if they exist.
- Inspect dependency files before assuming a library is available.
- Do not install packages without explicit approval.
- Prefer the existing package manager.
- Do not mix package managers unless the repository already does.
- Do not create lockfile churn unnecessarily.
- Use the standard library first for local checks.
- If a required tool is missing, report it and ask before installing.

Examples:

- Python: prefer `sys`, `os`, `pathlib`, `json`, and `subprocess` where appropriate.
- Node: use the existing package manager inferred from lockfiles.
- Docker: only use if Dockerfile/compose exists or the user requests containerization.
- Devcontainer: only add if the user requests it or the project already uses it.

## Environment Variable Policy

- Never print secret values.
- Prefer `.env.example` with names only.
- Document required variables.
- Distinguish required vs optional env vars.
- Avoid hardcoded secrets.
- Avoid reading actual `.env` unless explicitly approved.
- Compare referenced env vars in code/config with documented examples.
- Use safe example values.

## Port and Startup Policy

- Identify expected runtime port.
- Ensure the app can bind to the host required by container runtimes, usually `0.0.0.0` when containerized.
- Avoid hardcoded localhost for deployed service binding.
- Document the start command.
- Distinguish dev start vs production start.
- Avoid assuming an interactive shell.
- Prefer one clear startup path.

Do not blindly change host/port without inspecting framework behavior and user intent.

## Filesystem Policy

- Avoid absolute local paths.
- Avoid writing outside the project or approved runtime writable directories.
- Identify upload, temp, and cache directories.
- Ensure directories are documented or created safely.
- Do not assume persistent local disk unless the target runtime provides it.
- Avoid storing secrets or generated runtime state in the repository.

## Docker and Devcontainer Policy

- Inspect existing Dockerfile, compose, and devcontainer files before proposing changes.
- Avoid introducing Docker if the project does not need it.
- Do not rewrite Dockerfiles broadly.
- Prefer minimal changes.
- Keep devcontainer configuration aligned with runtime where useful.
- Document any mismatch.
- Do not add provider-specific deployment files unless the user asks.

## CI and Hosted Runtime Policy

- Inspect CI config if present.
- Do not modify CI secrets.
- Do not deploy.
- Do not push images.
- Do not change cloud resources.
- Align docs/config only unless the user explicitly asks for CI changes.
- Treat hosted runtime config as high-risk.

## Safe Modification Workflow

- Inspect first.
- Patch only requested or approved files.
- Preserve user changes.
- Avoid broad reformatting.
- Avoid dependency churn.
- Avoid lockfile churn unless necessary.
- Avoid deleting unknown config.
- Update docs when config behavior changes.
- Verify after changes.
- Report exact files changed.

## Validation Workflow

Local acceptance criteria:

- Root docs mention runtime command if relevant.
- Environment variables are documented.
- Startup command is documented.
- Port is documented.
- Health check is identified or gap is reported.
- Dependency files match usage.
- No unavailable library is introduced.
- No secret values are added.
- No destructive changes are made.
- Smoke check is documented or run.

## Expected Output

Audit output:

```markdown
# Runtime Parity Audit

Target runtime: <known/unknown>
Detected stack: <stack>

## Gaps

| Severity | Area | Finding | Smallest Fix |
|---|---|---|---|

## Safe Defaults

## Needs User Input

## Suggested Next Step
```

Plan output:

```markdown
# Runtime Parity Plan

## Assumptions

## Files to Change

## Minimal Changes

## Verification

## Approval Needed
```

Patch output:

```markdown
Changed:
- <file>: <change>

Verified:
- <check>

Skipped:
- <thing intentionally not changed>

Needs approval:
- <risky or external step>
```

## Escalation Points

Pause and ask before:

- Installing packages.
- Using network.
- Reading real secret values.
- Modifying cloud/KaaS settings.
- Changing CI secrets.
- Deploying.
- Deleting config files.
- Changing production startup behavior.
- Changing database migrations.
- Touching cross-workspace files.
- Introducing Docker/devcontainer from scratch.
- Making broad rewrites.

## Examples

### Example: Make Python API KaaS-Ready

User asks:
> Make this Python API KaaS-ready.

Behavior:
- Audit Python version, dependency files, start command, host/port binding, env docs, health check, and smoke checks without assuming KaaS-specific rules.

Smallest safe output:
- Runtime parity gaps and minimal docs/config changes needed.

Escalation:
- Ask before installing packages, reading `.env`, or changing hosted runtime settings.

### Example: Node App Has Wrong Port

User asks:
> The Node app works locally but fails after deploy because of the port.

Behavior:
- Inspect `package.json`, server startup code, README, env usage, and port binding.

Smallest safe output:
- Identify mismatch and propose using the runtime-provided port with a documented fallback.

Escalation:
- Ask before changing production startup behavior.

### Example: Missing `.env.example`

User asks:
> Audit env vars before we deploy.

Behavior:
- Compare env vars referenced in code/config with documented examples and avoid reading real `.env` values.

Smallest safe output:
- List missing variable names and propose `.env.example` names-only documentation.

Escalation:
- Ask before reading actual secret files.

### Example: Hardcoded Localhost

User asks:
> This app only works in the dev VM.

Behavior:
- Search for hardcoded localhost and local-only URLs in runtime paths.

Smallest safe output:
- Flag deployment-risk bindings and propose config-based host/URL values.

Escalation:
- Ask before changing public URLs or production config.

### Example: Dependency Used But Not Declared

User asks:
> Deployment says a module is missing.

Behavior:
- Inspect imports, dependency files, and lockfiles to confirm whether the module is declared.

Smallest safe output:
- Report the missing declaration or recommend replacing it with existing/standard functionality.

Escalation:
- Ask before installing or adding a dependency.

### Example: Dockerfile Exists But README Command Differs

User asks:
> Check why Docker starts differently than the README.

Behavior:
- Compare Dockerfile command, compose config, package scripts, README instructions, and exposed port.

Smallest safe output:
- Identify the mismatch and propose one clear documented startup path.

Escalation:
- Ask before rewriting Docker setup broadly.

### Example: Dev VM Has Global Package

User asks:
> It works in the dev VM but deploy cannot find the CLI.

Behavior:
- Check whether the CLI is declared in project dependencies, scripts, Dockerfile, or docs.

Smallest safe output:
- Report hidden global-state dependency and propose declaring or removing the assumption.

Escalation:
- Ask before adding dependencies or changing build images.

### Example: Intense Mode Before Patching Runtime Config

User asks:
> runtime-parity intense. Patch the runtime config.

Behavior:
- Produce the pre-edit runtime parity check before changing files.

Smallest safe output:
- Minimal patch plan with inspected files, risks, verification route, and approval needs.

Escalation:
- Ask if target runtime constraints or approval for config edits are missing.
