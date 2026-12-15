---
name: council
description: Trigger this if the user says 'council'.
---

# Council

Before auditing, address outstanding PR comments, fix known issues, and run
checks (skip fixes to code being replaced).

Run three read-only delegates in parallel (one flagship model from each of
three different providers at high reasoning effort, or whichever models the
user names).

Exclude the Gemini provider and all Gemini models unless the user explicitly
requests Gemini for this council. This applies to fallbacks and retries too.

For code reviews or `council N`, ask each delegate for a score out of 10. Tell
them to flag low-value or redundant tests and not deduct points for missing
permanent tests on narrow fixes or UI polish when proof is provided.

## Running rounds

- Verify each delegate's findings against the code as results arrive, but do
  not edit files until all delegates finish the round.
- Fix real bugs and run fresh rounds until every delegate hits `N/10` (or is
  satisfied).
- Fight scope creep: never add tests or helpers just to chase nits or higher
  scores. If the PR size starts to grow meaningfully from review changes, stop
  immediately and check with the user.

## Reporting

Report all results with model names in the thread. If a PR is open, add the
score table to its description. Use consistent reviewer numbers across rounds
and omit agent attribution. Do not post a comment.

```markdown
## Council review

Rounds: 2

| Reviewer | Round 1 | Round 2 |
| --- | --- | --- |
| 1 | 7/10 | 9/10 |
| 2 | 8/10 | 10/10 |
| 3 | 7/10 | 9/10 |
```

Write `no score` if a delegate omits one; never invent a score.
