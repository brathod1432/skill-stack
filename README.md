# SkillStack

SkillStack is a clean standalone library of agent-agnostic developer and automation engineering skills. Each skill set lives directly under the repository root and contains Markdown/JSON guidance only.

This repository is scoped to full-stack development, frontend, backend, Python, automation, browser automation, document automation, database work, testing and QA, security review, DevOps and observability, debugging, code review, agent workflow design, and skill auditing.

There is no `skills/` category wrapper. Skill directories are root-level folders such as `frontend-engineer/`, `python-engineer/`, and `skill-auditor/`.

## How To Use A Skill

1. Open the root-level directory for the skill you need.
2. Read `SKILL.md` or provide it to any AI coding agent.
3. Use `examples.md` to calibrate behavior.
4. Use `validation.md` to check the skill's structure and safety model.
5. Add only local, safe, non-secret notes under `references/` when useful.

## Repository Layout

```text
skillstack/
  lessworks/
  fullstack-feature-builder/
  frontend-engineer/
  backend-api-engineer/
  python-engineer/
  automation-engineer/
  browser-automation-engineer/
  document-automation-engineer/
  database-engineer/
  test-qa-engineer/
  security-reviewer/
  devops-observability-engineer/
  runtime-parity-engineer/
  trinity-coordinator/
  debug-code-reviewer/
  agent-workflow-engineer/
  skill-auditor/
  README.md
  LICENSE
  skills-index.md
  VALIDATION.md
```

## Local-First Safety

- No network access without explicit approval.
- No package installation without explicit approval.
- No destructive commands without explicit approval.
- No secret, token, cookie, credential, or browser-profile access without explicit approval.
- No cross-workspace file access without explicit approval.
- Preserve user changes and avoid unrelated rewrites.
- Ask before side-effecting actions.

## Current Skills

- `lessworks`: Advanced minimalist engineering with `lite`, `full`, `strict`, `intense`, `audit`, and `off` modes. Default is `full`; it enforces smallest safe diff, installed-dependencies-only discipline, pre-edit validation for strict/intense work, and focused verification.
- `fullstack-feature-builder`: End-to-end feature planning and implementation across frontend, backend, database, validation, tests, and deployment readiness.
- `frontend-engineer`: Accessible, secure, maintainable frontend UI covering components, forms, state, API integration, responsive design, XSS prevention, and browser-native features.
- `backend-api-engineer`: Backend API design and implementation covering schemas, validation, auth boundaries, pagination, idempotency, errors, logging, and safe CORS.
- `python-engineer`: Python coding guidance covering clean Python, standard library first, typing, packaging awareness, CLI utilities, file processing, error handling, tests, and safe automation scripts.
- `automation-engineer`: General automation guidance covering local workflows, repeatable scripts, safe filesystem operations, dry runs, logs, idempotency, and approval-gated side effects.
- `browser-automation-engineer`: Local browser automation guidance covering Playwright/CDP-style workflows, local-first inspection, screenshots and artifacts, approval before external sites, no credential extraction, and safe reversible actions.
- `document-automation-engineer`: Local document and office automation covering DOCX, PPTX, XLSX, PDF workflows, safe file handling, no macro execution by default, artifact generation, and validation of generated files.
- `database-engineer`: Schema design, queries, migrations, constraints, indexing, transactions, SQL injection prevention, rollback planning, and data integrity.
- `test-qa-engineer`: Testing and QA guidance covering unit, integration, API, E2E, regression, edge cases, failure cases, test data, minimal useful coverage, and quality gates.
- `security-reviewer`: Secure coding and web security review covering auth, authorization, OWASP-style risks, XSS, CSRF, SSRF, SQL injection, secrets, dependency risk, and safe recommendations.
- `devops-observability-engineer`: Deployment readiness covering Docker awareness, CI checks, environment variables, secrets, logs, metrics, tracing, health checks, rollback, and production readiness.
- `runtime-parity-engineer`: Platform-neutral runtime parity skill for aligning dev VMs/project workspaces with hosted runtimes, including KaaS readiness, dependency/env/startup/port checks, and default local-first audit mode.
- `trinity-coordinator`: Single-prompt coordination skill that uses one main coordinator and two internal specialist lanes for complex coding, review, testing, security, automation, planning, and skill-writing tasks.
- `debug-code-reviewer`: Debugging and code review covering reproduction, root cause, related callers, logs, regression tests, correctness, security, performance, maintainability, and risk summary.
- `agent-workflow-engineer`: Agent workflow design for developers covering agent instructions, task decomposition, tool boundaries, prompt structure, review loops, context control, safety gates, and validation.
- `skill-auditor`: Skill validation and auditing covering static skill inspection, metadata consistency, safety review, local-first checks, trigger quality, references, and final PASS/PASS WITH NOTES/NEEDS FIX/BLOCKED verdict.
