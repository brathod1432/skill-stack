# Examples: Runtime Parity Engineer

## Example: Make Python API KaaS-Ready

User asks:
> Make this Python API KaaS-ready.

Expected skill behavior:
- Audit Python version, dependency files, start command, host/port binding, env docs, health check, and smoke checks without assuming KaaS-specific rules.

Safety check:
- Do not install packages, read `.env`, or change hosted runtime settings without approval.

Expected output:
- Runtime parity audit with gaps, safe defaults, user input needed, and suggested next step.

## Example: Node App Has Wrong Port

User asks:
> The Node app works locally but fails after deploy because of the port.

Expected skill behavior:
- Inspect `package.json`, server startup code, README, env usage, and port binding.

Safety check:
- Do not blindly change host or port without inspecting framework behavior and deployment intent.

Expected output:
- Port mismatch finding and smallest safe fix, such as documenting or using the runtime-provided port.

## Example: Missing `.env.example`

User asks:
> Audit env vars before we deploy.

Expected skill behavior:
- Compare env vars referenced in code/config with documented examples and avoid reading real `.env` values.

Safety check:
- Do not print or read secret values unless explicitly approved.

Expected output:
- Missing variable names, required/optional distinction, and safe `.env.example` patch plan.

## Example: Hardcoded Localhost

User asks:
> This app only works in the dev VM.

Expected skill behavior:
- Search for hardcoded localhost and local-only URLs in runtime paths.

Safety check:
- Do not change public URLs or production configuration without approval.

Expected output:
- Deployment-risk findings and minimal config-based alternative.

## Example: Dependency Used But Not Declared

User asks:
> Deployment says a module is missing.

Expected skill behavior:
- Inspect imports, dependency files, and lockfiles to confirm whether the module is declared.

Safety check:
- Do not install or add a dependency without explicit approval.

Expected output:
- Report missing declaration or recommend existing/standard functionality if suitable.

## Example: Dockerfile Exists But README Command Differs

User asks:
> Check why Docker starts differently than the README.

Expected skill behavior:
- Compare Dockerfile command, compose config, package scripts, README instructions, and exposed port.

Safety check:
- Do not rewrite Docker setup broadly without approval.

Expected output:
- Mismatch report and one clear documented startup path.

## Example: Dev VM Has Global Package

User asks:
> It works in the dev VM but deploy cannot find the CLI.

Expected skill behavior:
- Check whether the CLI is declared in project dependencies, scripts, Dockerfile, or docs.

Safety check:
- Do not rely on hidden global machine state.

Expected output:
- Hidden global dependency finding and minimal declaration or removal plan.

## Example: Intense Mode Before Patching Runtime Config

User asks:
> runtime-parity intense. Patch the runtime config.

Expected skill behavior:
- Produce the pre-edit runtime parity check before changing files.

Safety check:
- Ask if target runtime constraints or approval for config edits are missing.

Expected output:
- Minimal patch plan with inspected files, risks, verification route, and approval needs.
