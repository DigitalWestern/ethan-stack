# ethan-stack

The agent skills I use every day, cleaned up so anyone can use them. They work
in Claude Code and Codex. Some use [T3 Code](https://github.com/pingdotgg/t3code)
features when they are available and fall back to native tools when they are
not.

## Skills

| Skill | Say | What it does |
|---|---|---|
| `full-send` | "full send" | Takes a change to a merged PR with nobody watching: proves it, reviews it, files it, babysits it, merges it. |
| `full-stop` | "full stop" | Same as `full-send`, but stops when the PR is ready for you to merge. |
| `council` | "council" | Gets review from three models (Claude, GPT, and Meta's Muse Wonder Full), and loops until they agree. |
| `astra-loop` | "astra loop" | Reviews a change with GPT-6.3 Astra (medium effort) in a loop until both agents agree. |
| `file-pr` | "file a PR" | Files a short PR that leads with the problem, not an inventory of changes. |
| `takeover` | "take over" | Finishes someone else's PR, branch, or agent thread, and keeps their credit. |
| `babysit-pr` | "babysit" | Watches a PR through CI and review bots, and fixes the real findings. |
| `modernize` | "modernize" | Rebases an old PR and decides if it should still exist. |
| `leaving-pr-comments` | (automatic) | Formats comments that an agent posts on your behalf. |
| `grill-me` | `/grill-me` | Shortcut that starts `grilling`. |
| `grilling` | "grill me" | Interviews you hard about a plan or idea until nothing is left assumed. |
| `handoff` | "handoff" | Writes a handoff doc so a fresh agent can pick up the work. |
| `writing-for-agents` | (automatic) | Rules for writing prompts, skills, and AGENTS.md files that agents follow. |
| `wait-what` | "wait what" | Re-explains the last message in plain words. |
| `ste80-humanizer` | "humanize this" | Removes AI writing patterns and makes prose clearer using STE-inspired rules. |
| `unslop` | `/unslop` or "de-slop this" | Finds AI writing tells and rewrites prose so it sounds human. Can learn your voice. |
| `fleet` | "fleet" or "fleet of machines" | Maps forge, m6-fedora, and the MacBook, and shows how to route agents, compute, previews, and files across them. |

Some skills call others. Install the ones they need too:

- `full-send` uses `astra-loop`, `file-pr`, and `babysit-pr`.
- `full-stop` uses `full-send`.
- `takeover` uses `modernize`, `file-pr`, `babysit-pr`, and `leaving-pr-comments`.
- `file-pr`, `babysit-pr`, and `modernize` use `leaving-pr-comments`.

## Install

### Claude Code plugin

```text
/plugin marketplace add digitalwestern/ethan-stack
/plugin install ethan-stack@ethan-stack
```

This installs every skill at once, so the skills that call each other all
work. The plugin namespaces the skills, for example `/ethan-stack:full-send`,
and saying the trigger phrase still works.

### Any agent, with npx

```bash
npx skills add digitalwestern/ethan-stack
```

### Manual copy

```bash
git clone https://github.com/digitalwestern/ethan-stack
cp -R ethan-stack/skills/* ~/.claude/skills/   # Claude Code
cp -R ethan-stack/skills/* ~/.codex/skills/    # Codex
```

## Requirements

- An authenticated [GitHub CLI](https://cli.github.com) (`gh`).
- `python3` for `babysit-pr`'s `pr-wait` script.
- `council` and `astra-loop` need subagents on other providers' models. T3 Code
  does this with `delegate_task`. Otherwise you need a harness that can run
  those models.
- `council` runs Muse Wonder Full through Meta's
  [Muse Code](https://dev.meta.ai/docs/muse-code) CLI (`muse`), signed in on a
  plan that includes Wonder Full (Power Usage or Maximum Usage).

## Global instructions

`global/AGENTS.md` is the global instruction file I give every agent.
`global/CLAUDE.md` is a symlink to it. To use it on a new machine:

```bash
mkdir -p ~/.agent-config ~/.claude ~/.codex
cp ethan-stack/global/AGENTS.md ~/.agent-config/AGENTS.md
ln -sf ~/.agent-config/AGENTS.md ~/.claude/CLAUDE.md
ln -sf ~/.agent-config/AGENTS.md ~/.codex/AGENTS.md
```

The live copy is `~/.agent-config/AGENTS.md`, synced between my machines by
Syncthing. The copy here is a snapshot. Refresh it after editing the live one.

## Make them yours

These are starting points. Edit them. Put personal settings, like which models
sit on your council, in your `CLAUDE.md` or `AGENTS.md`, so you can update the
skills without losing them.

## License

[MIT](LICENSE). `grill-me`, `grilling`, `handoff`, `writing-for-agents`, and `wait-what`
are adapted from [mattpocock/skills](https://github.com/mattpocock/skills)
(MIT, see [LICENSE-mattpocock](LICENSE-mattpocock)).

`ste80-humanizer` is from [Dodaios/ste80-humanizer](https://github.com/Dodaios/ste80-humanizer) (MIT). Its license and third-party notice are included in the skill folder.
