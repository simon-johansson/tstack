# tstack

The agent skills I use every day, cleaned up so anyone can use them. They work
in Claude Code and Codex. Some use [T3 Code](https://github.com/pingdotgg/t3code)
features when they are available and fall back to native tools when they are
not.

## Skills

| Skill | Say | What it does |
|---|---|---|
| `full-send` | "full send" | Proves the change, opens the PR, babysits it, and merges it. Switches to `full-stop` for `encoredev` targets. |
| `full-stop` | "full stop" | Prepares a PR for you to merge and marks it as draft on pushback. |
| `council` | "council" or "council 9" | Reviews with three providers or the models you name until satisfied or the requested score is reached. Gemini requires an explicit request. |
| `sol-loop` | "sol loop" | Reviews a change with GPT Sol in a loop until both agents agree. |
| `astra-loop` | "astra loop" | Runs `sol-loop` with GPT Astra as the reviewer. |
| `file-pr` | "file a PR" | Files a short PR that leads with the problem, not an inventory of changes. |
| `takeover` | "take over" | Finishes someone else's PR, branch, or agent thread, and keeps their credit. |
| `babysit-pr` | "babysit" | Watches a PR through CI and review bots, and fixes the real findings. |
| `modernize` | "modernize" | Rebases an old PR and decides if it should still exist. |
| `catch-up` | "catch up" | Gets you back into an old thread: drops and cleans up obsolete work, or modernizes it and summarizes where it stands. |
| `leaving-pr-comments` | (automatic) | Formats comments that an agent posts on your behalf. |

Some skills call others. Install the ones they need too:

- `full-send` and `full-stop` use `file-pr` for PR details and `babysit-pr` for
  checks and reviews. For a second opinion, request `astra-loop` with
  `full-stop` or `sol-loop` with `full-send`.
- `astra-loop` uses `sol-loop`.
- `full-send` also needs `full-stop` for `encoredev` repositories.
- `takeover` uses `modernize`, `file-pr`, `babysit-pr`, and `leaving-pr-comments`.
- `file-pr`, `babysit-pr`, `modernize`, and `catch-up` use `leaving-pr-comments`.

## Install

```bash
git clone https://github.com/t3dotgg/tstack
cp -R tstack/skills/* ~/.claude/skills/   # Claude Code
cp -R tstack/skills/* ~/.codex/skills/    # Codex
```

## Requirements

- An authenticated [GitHub CLI](https://cli.github.com) (`gh`).
- `python3` for `babysit-pr`'s `pr-wait` script.
- `council`, `sol-loop`, and `astra-loop` need subagents on other providers'
  models. T3 Code does this with `delegate_task`. Otherwise you need a harness
  that can run those models.

## Make them yours

These are starting points. Edit them. Put personal settings, like which models
sit on your council, in your `CLAUDE.md` or `AGENTS.md`, so you can update the
skills without losing them.

## License

[MIT](LICENSE)
