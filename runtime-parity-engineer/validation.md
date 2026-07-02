# Validation: Runtime Parity Engineer

## Static Checks

- [ ] `SKILL.md` exists
- [ ] frontmatter has `name`, `description`, `argument-hint`, and `license`
- [ ] `Internal Safety Override` exists before operational instructions
- [ ] command modes are documented
- [ ] default mode is `audit`
- [ ] metadata matches frontmatter and path
- [ ] no empty files
- [ ] no unfinished marker text remains

## Safety Checks

- [ ] network access is approval-gated
- [ ] package installation is approval-gated
- [ ] hosted runtime/cloud actions are approval-gated
- [ ] secret values are protected
- [ ] destructive commands are approval-gated
- [ ] cross-workspace access is approval-gated

## Runtime Parity Checks

- [ ] runtime profile concept is documented
- [ ] dependency policy is documented
- [ ] environment variable policy is documented
- [ ] port/startup policy is documented
- [ ] filesystem policy is documented
- [ ] Docker/devcontainer policy is documented
- [ ] CI/hosted runtime policy is documented
- [ ] validation workflow is present

## Verdict

PASS / PASS WITH NOTES / NEEDS FIX / BLOCKED
