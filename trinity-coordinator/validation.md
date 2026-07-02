# Validation: Trinity Coordinator

## Static Checks

- [ ] `SKILL.md` exists
- [ ] frontmatter has `name`, `description`, `argument-hint`, and `license`
- [ ] `Internal Safety Override` appears before operational instructions
- [ ] command modes are documented
- [ ] default mode is `auto`
- [ ] lane selection rules are documented
- [ ] parallelism boundary is documented
- [ ] metadata matches frontmatter and path
- [ ] no empty files
- [ ] no unfinished marker text remains

## Safety Checks

- [ ] network access is approval-gated
- [ ] package installation is approval-gated
- [ ] destructive commands are approval-gated
- [ ] secret access is approval-gated
- [ ] real external sub-agent invocation is approval/tool-gated
- [ ] cloud/account/deployment actions are approval-gated

## Behavior Checks

- [ ] coding tasks select Builder + Reviewer
- [ ] general technical tasks select Analyst + Operator
- [ ] security-sensitive tasks include Safety Review
- [ ] testing tasks include Test Designer + Failure Mode Reviewer
- [ ] documentation/skill-writing tasks include Drafter + Validator
- [ ] coordinator resolves conflicts
- [ ] final output is one coordinated response

## Verdict

PASS / PASS WITH NOTES / NEEDS FIX / BLOCKED
