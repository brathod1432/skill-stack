# Examples: Skill Auditor

## Example: Skill audit

User asks:
> Audit this skill folder.

Skill behavior:
- Inspect required files, safety rules, metadata, examples, and references.

Safety check:
- Do not run bundled scripts.

Expected output:
- Findings and verdict.

## Example: Metadata check

User asks:
> Check whether metadata matches the skill.

Skill behavior:
- Compare JSON name, path, category, license, and frontmatter.

Safety check:
- Do not expose private paths.

Expected output:
- Mismatch list.

## Example: Safety review

User asks:
> Is this skill safe to use locally?

Skill behavior:
- Check network, package install, destructive command, secret, and account gates.

Safety check:
- Flag unsafe defaults.

Expected output:
- Safety findings.

## Example: Trigger quality

User asks:
> Improve this skill's trigger description.

Skill behavior:
- Make activation and non-activation conditions specific.

Safety check:
- Do not copy external wording.

Expected output:
- Rewritten frontmatter suggestion.

## Example: Final validation

User asks:
> Run a four-cycle validation on these skills.

Skill behavior:
- Check structure, scope, safety, metadata, cleanup, and readiness.

Safety check:
- No external downloads or installs.

Expected output:
- PASS/PASS WITH NOTES/NEEDS FIX/BLOCKED verdict.
