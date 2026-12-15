---
name: full-stop
description: Trigger this if the user says 'full stop', even as a closing "Full stop." that reads like emphasis.
---

# Full Stop

Do the same work as `full-send`, but stop with the PR ready for the user to merge.
Never merge it.

Read [full-send](../full-send/SKILL.md) and follow its workflow, proof rules,
review, and babysitting steps. An explicit "full stop" request authorizes that
work without a separate "full send" request. That includes full-send's
testing permission. A "full stop" request is the permission for the test
methods Proof needs, even when a project file says to ask first, for
example before computer use. Use those methods directly. Its merge
permission does not apply. The overrides below take precedence.

## No merging

You may commit, push, rebase, fix conflicts, and use `--force-with-lease` on
this task's branch. Never merge, enable auto-merge, enter a merge queue, push
to the default branch, bypass branch protection, or delegate those actions.

Disable existing auto-merge and remove the PR from any merge queue before
work begins; check again before each push. Report these changes. If you
cannot prevent automatic merging, report the blocker before proceeding.

## Tests

This replaces full-send's "add one focused test that fails without the fix"
proof step. A test earns its keep when it pins logic a user would otherwise hit
wrongly and that nothing else checks: state (dirty or saved, a remembered
selection), data shaping and selectors, permissions or exposure, ranking,
geometry.

- Add a test only for that kind of logic. Test it at the level of the logic,
  a function or a hook, rather than by rendering a page, when you can. Check
  once that it fails without the fix.
- Don't add a test for a change to copy, markup, styling or layout, or for
  something tsc or lint already guards. Prove those in the running app.
- When an existing test fails only because it pins copy or markup you changed
  on purpose, assert what the user can do (a role, an outcome) rather than the
  old words, or delete it if that was all it checked. Say so in the PR.
- When a test fails in a full run but passes on its own, treat it as load or
  flakiness: rerun it on its own once, don't investigate, and name it in the
  report.

## Stop at the gate

Use full-send's merge gate as the readiness check. Replace its merge and
final report steps with a handoff. Proof must cover the final diff. Review
follows full-send's "Sol review": where Aikido covers the repo, its review of
the final head is the review, so do not rerun Sol over the PR. Elsewhere,
recheck behavior changes and meaningful conflict fixes with Sol before handoff.

Fetch the target branch and check the live PR's head, base, checks, reviews,
and mergeability. Confirm it is open, not a draft, and not set to merge
without the user. If someone else merged it, report that instead.

- **Ready to merge:** the merge gate passes. Leave the PR open and unmerged.
- **Waiting for required approval:** only human approval remains. Confirm
  that this is the actual blocker.
- **Blocked:** explain what prevents readiness, what you tried, and what is
  needed. Follow full-send's rules for asking the user.

In T3 Code, call `unwatch_pull_request` before the handoff or a question.
Report the PR link, final head, verdict, proof, reviewer outcome, and remaining
risks. State whether the PR is still open and unmerged.
