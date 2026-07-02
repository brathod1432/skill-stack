# Trinity Test 1: Coding Task

User request:
> Fix this API validation bug with the smallest safe change and add a quick test.

Coordinator decision:
- Use Builder + Reviewer because this is a coding bug-fix task with validation and regression-test risk.

Lane summaries:
- Builder: Patch the validation boundary only; reject missing or non-string `email` before downstream processing.
- Reviewer: Add one regression case for missing email and one for malformed email; do not add a new validation framework.

Result:
- Proposed minimal patch: update the existing request validator, not every caller.
- Proposed quick tests: missing `email`, invalid `email`, and valid payload.

Verified:
- Single-prompt coordination only; no external sub-agent call is needed for this result.

Skipped:
- New validation dependency, broad API rewrite, and unrelated formatting.
