# Examples: Database Engineer

## Example: Unique slug

User asks:
> Make team slugs unique.

Skill behavior:
- Add a constraint or index and handle conflicts.

Safety check:
- Use parameterized access and migration tooling.

Expected output:
- Migration summary and rollback notes.

## Example: Slow query

User asks:
> Orders are slow when filtered by status.

Skill behavior:
- Inspect query shape and add a targeted index if justified.

Safety check:
- Keep tenant scope in the query.

Expected output:
- Root cause and verification.

## Example: Transfer transaction

User asks:
> Make account transfers reliable.

Skill behavior:
- Use a transaction and guarded updates.

Safety check:
- Prevent negative balances.

Expected output:
- Transaction plan and tests.

## Example: Drop column

User asks:
> Remove this old column.

Skill behavior:
- Check reads/writes, data preservation, and migration order.

Safety check:
- Avoid destructive migration without rollback notes.

Expected output:
- Safe sequence.

## Example: Raw SQL review

User asks:
> Review this SQL builder.

Skill behavior:
- Find injection risks and replace string concatenation.

Safety check:
- Never concatenate untrusted values.

Expected output:
- Findings and safe query pattern.
