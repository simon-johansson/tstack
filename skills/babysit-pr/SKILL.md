---
name: babysit-pr
description: Monitor a pull request through review and CI. Use when the user asks to monitor, watch, or babysit a PR.
---

# Babysit PR

## Waiting

Never write your own polling or `sleep` loop. Use one watcher per PR:

- **In T3 Code:** Handle current checks and comments first, then call
  `watch_pull_request` and end your turn. Call `unwatch_pull_request` before
  handing off, blocking, or asking the user a question.
- **Outside T3 Code:** Run `scripts/pr-wait <pr> [--repo owner/name] [--until ready|green|any-change]`
  from this skill's directory (exit 0 = ready/merged, 1 = needs action, 2 = bad
  input). Use `ready` for Greptile, Macroscope, or Aikido. With none of these
  bots, use `green` and check reviews and approvals separately.

Check required approvals after each push. A push can dismiss an approval
from `encore-review`. Give it time to review the new head. If only a human
approval remains, stop watching and report that blocker. Outside T3,
`pr-wait` prints a missing approval once and keeps watching.

If a wake needs no action, end your turn silently (never post "still waiting").
If watching fails on GitHub rate limits, check
`gh api rate_limit --jq .resources.graphql` and use REST endpoints
(`gh api repos/<owner>/<repo>/pulls/<n>` and `.../commits/<sha>/check-runs`)
when GraphQL is low.

## Reviews and CI

- Act only on checks and comments newer than the latest push. Read the whole
  thread for the latest verdict. Verify each finding against the code, fix
  the cause, and check the diff for the same mistake elsewhere.
- Use `leaving-pr-comments` for all replies. Reply after pushing a fix and
  name the commit, the change, and the covering test if there is one.
- Read `.macroscope/check-run-agents/*.md` if present before replying to
  Macroscope findings.
- CodeRabbit is advisory: fix real bugs it catches, but never wait for it or
  hold a merge on it.
- Dismiss false positives or low-value asks with a written reason and resolve
  the thread, subject to the Aikido rules below.
- Keep the PR small: prove each fix, keep a permanent test only if it clears
  the repo's testing bar, and prefer deleting or narrowing code. If review
  fixes start growing the PR meaningfully, stop immediately and check with the
  user.

## Aikido

Aikido (`aikido-pr-checks`) learns from dismissals. Fix High and Critical
findings or ask the user. Never dismiss or manually resolve either severity
without explicit user approval. For all severities, let Aikido re-review
the latest push and resolve fixes first. Never resolve a thread it disputes.

## CI failures and loop limits

- Read the failed logs. Reproduce PR failures locally where possible, fix
  them, and verify. Suspect a flake only if the PR leaves the failing code
  untouched and the check passes locally or also fails on the base branch.
  Rerun only failed jobs. If the same failure recurs after two reruns,
  investigate it as a real failure. Report evidence of base failures
  instead of changing code.
- If a finding returns a third time, fix the cause or give a final reason
  and resolve it where permitted. If it returns again, report a blocker.
  Report any limits reached. Stop earlier if review fixes grow the PR
  meaningfully or require a user decision.

## Base branch and merge

- Run `git fetch` and check `main` before calling the PR ready or merging
  (`watch_pull_request` alerts on conflicts, not `BEHIND`). Rebase if `BEHIND`,
  `DIRTY`, or if new base commits touch this PR's files.
- If another PR makes this one obsolete, unwatch, report it, and ask before
  closing unless closure was authorized.
- Merge only if explicitly requested; otherwise unwatch and report that the PR
  is ready.
