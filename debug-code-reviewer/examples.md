# Examples: Debug Code Reviewer

## Example: Intermittent error

User asks:
> Debug intermittent 500s on order creation.

Skill behavior:
- Trace request flow, transactions, retries, and logs.

Safety check:
- Do not expose customer payloads.

Expected output:
- Root cause, fix, and regression test.

## Example: Patch review

User asks:
> Review this API change.

Skill behavior:
- Lead with correctness, security, performance, and maintainability findings.

Safety check:
- Check validation and auth boundaries.

Expected output:
- Findings first, then summary.

## Example: Slow dashboard

User asks:
> The dashboard is slow now.

Skill behavior:
- Compare changed paths, query counts, payload size, and rendering work.

Safety check:
- Keep authorization filters intact.

Expected output:
- Bottleneck and verification.

## Example: Broken form

User asks:
> Profile says saved but data is unchanged.

Skill behavior:
- Check client state, API response, validation, persistence, and cache.

Safety check:
- Do not bypass server validation.

Expected output:
- Reproduction and fix summary.

## Example: Regression test

User asks:
> Add coverage for this fixed bug.

Skill behavior:
- Capture the original failure with the smallest stable test.

Safety check:
- Avoid brittle implementation assertions.

Expected output:
- Test name and command result.
