# clx

**Use your own Claude Code accounts as one: start on the account with the most room, and move a
running session to the next one when it reaches its usage limit.**

For Linux users who have more than one Claude subscription of their own, say a personal plan and a
work plan.

[![tests](https://github.com/KrasimirKralev/clx/actions/workflows/test.yml/badge.svg)](https://github.com/KrasimirKralev/clx/actions/workflows/test.yml)
[![latest release](https://img.shields.io/github/v/release/KrasimirKralev/clx)](https://github.com/KrasimirKralev/clx/releases/latest)
[![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

<p align="center">
  <img src="docs/demo.svg" alt="Terminal: clx --status lists three accounts with their 5-hour and 7-day usage, clx starts on the one with room, and the hand-off log shows the running session moving from Personal to Side" width="900">
</p>

> Unofficial; not affiliated with Anthropic. Read [Use it within Anthropic's terms](#use-it-within-anthropics-terms) before you start.

## What it does for you

- **Picks the account at launch.** `clx` looks at the 5-hour, weekly and per-model limits of every
  account and starts Claude Code on one with room.
- **Moves a running session.** At your threshold (90% by default) clx points the same session at
  another account. You don't restart or run `/login`; the process and its conversation stay.
- **Shares one setup.** Your accounts use the same `settings.json`, `CLAUDE.md`, skills, agents,
  plugins, hooks and project history.
- **Lets you park an account.** `clx --pause <name>` keeps it out of use for a few days.
- **Stays inspectable.** Stdlib-only Python and a little bash, no dependencies. `--uninstall`
  removes the programs and the hook.

## Install

You need Linux, Python 3 and [Claude Code](https://claude.com/claude-code), logged in at least once.

```bash
curl -fsSLO https://github.com/KrasimirKralev/clx/releases/download/v1.0.1/clx.tar.gz
curl -fsSLO https://github.com/KrasimirKralev/clx/releases/download/v1.0.1/clx.tar.gz.sha256
sha256sum -c clx.tar.gz.sha256 && tar xzf clx.tar.gz && ./clx/install.sh
```

This installs version 1.0.1; the [releases page](https://github.com/KrasimirKralev/clx/releases) lists
newer ones. Add `--alias` after `install.sh` to make a plain `claude` go through clx.

The installer copies `clx`, `clx-move` and `cm-login` to `~/.local/bin` (put it on your `PATH`),
adds a hook to `~/.claude/settings.json` (backed up first) and links your shared settings into any
`~/.claude-*` account dirs you already have.

<details>
<summary>Install from source, or update</summary>

```bash
# from source
git clone https://github.com/KrasimirKralev/clx && ./clx/install.sh
```

To update, run the install lines above with the newer version number in both addresses. A replaced
program is kept beside the new one as `*.bak-<date>`.

</details>

## First use

```bash
cm-login work you@work.example    # log a second account into ~/.claude-work
clx --status                      # every account and which one clx would pick
clx                               # start Claude Code
```

`clx --status` with three accounts, `work` set as the primary (example addresses):

```text
   ACCOUNT   EMAIL             5H   7D   RESET-IN  CACHE  STATUS
   Personal  you@home.example  12%  34%  2h        40s    ok
   Side      you@side.example  0%   78%  2h        40s    ok
P  Work      you@work.example  93%  61%  2h        40s    ok

model: unknown  (every window counts)
primary: Work (you@work.example)
threshold 90%  |  would launch: Personal (Work 5h 93% ≥ 90)  |  next: Side (worst 7d 78%)
* = active (last clx launch)   P = primary   |  /usage calls: 0 this run, 0 since the cache was created
```

`clx` then says where it starts, and hands over to Claude Code:

```text
clx → Personal (Work 5h 93% ≥ 90)
```

Your existing `~/.claude` login counts as an account. Arguments clx does not know go straight to
`claude`, so `clx -c`, `clx -p "…"` and `clx --model …` work as usual.

**When a session moves** you get a desktop notification (if `notify-send` and a desktop session are
there). Claude is told in one line of hook context, which does not show in your transcript:

```text
[clx] this session moved from Personal (5h 91%) to Side (worst 7d 78%); nothing to do, continue normally.
```

`clx --status` lists the live sessions and their moves, and `~/.claude/clx-handoff.log` keeps them.

## How it works

Claude Code keeps each login in a config dir (`CLAUDE_CONFIG_DIR`) and reads that dir's
`.credentials.json` again for each request. clx builds on that:

```mermaid
flowchart LR
  CC["Claude Code<br/>(one running session)"] -->|CLAUDE_CONFIG_DIR| S["~/.clx-sessions/PID"]
  S -->|".credentials.json (symlink)"| W["~/.claude-work"]
  S -. "re-pointed at the limit" .-> P["~/.claude-personal"]
  H["hook + watcher"] -->|"usage cache, 3 min"| S
```

1. Each account lives in `~/.claude-<name>`.
2. `clx` starts each interactive session in its own dir, `~/.clx-sessions/<pid>`, whose
   `.credentials.json` is a symlink into one account's dir.
3. A hook checks usage on each prompt, at the end of each turn and after tool calls (at most one
   check every 20 s). It reads a local cache and never waits on the network.
4. At the threshold, clx re-points the symlink to the account with the most room. The next request
   goes out on that account.
5. A small watcher per session makes the same check every 30 s, so a session that is waiting on
   background agents is covered too. It also copies a refreshed login back into its account's dir.

## Commands

| Command | What it does |
|---|---|
| `clx` | Start Claude Code on the primary, or on the account with the most room. |
| `clx --status` | Every account: usage per window, time to refill, login state, live sessions. |
| `clx --use <name>` | Start on that account, whatever its usage (not if parked or logged out). |
| `clx --sync` | Fetch usage for every account now, instead of using the 3-minute cache. |
| `clx --threshold <n>` | Use another limit, in percent, for this run. |
| `clx --pause <name> [--days N \| --until YYYY-MM-DD \| --until never]` | Park an account, for 3 days unless you say otherwise. clx never starts on it and moves sessions off it. |
| `clx --resume <name>` | Put a parked account back (inside a session, use `--unpause`). |
| `clx --init` | Link your shared setup into every `~/.claude-*` dir again. Anything it replaces is kept as `*.pre-clx`. |
| `clx-move <name>` | Move every running clx session to one account now (`--dry-run` to preview). |
| `cm-login <name> [email]` | Log an account into `~/.claude-<name>`. If your browser is signed in to another account, open the link in a private window. |
| `cm-login status` | Who is logged in to which dir. |

### Settings

`~/.claude/cc.json` (optional):

```json
{ "threshold": 90, "primary": "work" }
```

- `threshold`: the usage % at which a session moves on.
- `primary`: the account to prefer while it is under the threshold. With no primary, clx starts on
  the account with the most room.

For one run: `CC_THRESHOLD`, `CC_PRIMARY`, `CLX_NO_NOTIFY=1` (no desktop popup) and
`CLX_NO_SESSION=1` (start on the chosen account without hand-offs).

## Requirements and limits

- **Linux only.** clx relies on `/proc`, Linux file locks, and Claude Code keeping its login in
  `.credentials.json`. The installer refuses to run on other systems.
- **Claude subscription logins only** (Pro, Max), not API keys.
- **It rests on how Claude Code behaves today.** Re-reading the login on each request is not a
  documented interface, so a Claude Code update can break the hand-off.
- **Only sessions started through `clx` can move.** A plain `claude` session at the threshold is
  told to suggest `/exit` and `clx -c`. `install.sh --alias` routes `claude` through clx.
- **A session in a rate-limit countdown waits for you after a move.** Press Esc and type `continue`.
- **At most one automatic move per session in 10 minutes** (a dead login is left at once).
- **When every account is over the threshold, the session stays where it is.** If only a per-model
  weekly cap blocks you, clx suggests switching the model instead.
- **Two sessions on one account can, rarely, force a new login.** This and the other open findings
  are in [issue #1](https://github.com/KrasimirKralev/clx/issues/1).

## Use it within Anthropic's terms

clx is for moving between accounts that are **all yours**, for example a personal and a work subscription.

- Anthropic's [Consumer Terms](https://www.anthropic.com/legal/consumer-terms) forbid sharing an account or its login with anyone else. Never put someone else's account in clx, and never pool accounts with other people.
- The [Usage Policy](https://www.anthropic.com/legal/aup) forbids using another account to get around a ban. It also forbids creating multiple accounts to get around product restrictions.
- The terms don't say whether moving between your own accounts at a usage limit counts as that. Anthropic's own advice at a limit is to upgrade, buy usage credits, or wait for the reset. Read the terms and decide for yourself; you are responsible for how you use your accounts.

What clx does on the wire:

- Requests to Claude are sent by the official Claude Code client, with that account's own login. clx doesn't proxy, resell or modify that traffic.
- clx's own usage checks go only to Anthropic's usage endpoint, sent as `clx/<version>`.

## Security and privacy

- **Network.** clx sends one kind of request: a `GET` to `https://api.anthropic.com/api/oauth/usage`
  with each account's token, at most every 3 minutes per account, and every 30 s once an account a
  session is on nears the threshold. It never sends a token anywhere else and never refreshes one;
  Claude Code does that. There is no background service: the checks happen while you run clx.
- **Files.** clx writes to `~/.claude.json`, `~/.claude`, `~/.claude-*` and `~/.clx-sessions`; the
  installer also writes `~/.local/bin`, and `~/.bashrc` with `--alias`. Logs and notices name
  accounts but never contain tokens. The full list is in [SECURITY.md](SECURITY.md).
- **Folder trust.** clx copies folder trust from your own `~/.claude.json`. It never marks a folder
  trusted that you haven't accepted.
- **Reviewed.** Before the first release, a separate security review pass covered token handling,
  network, file modes, injection, symlinks and the installer. It was done with AI review agents; it
  is not a third-party audit. Every fix has a test in `test/test-security.py`.
- **Reporting.** See [SECURITY.md](SECURITY.md) to report a vulnerability privately.

## FAQ

**Will my conversation survive a move?**
It is the same process and the same conversation. Only the login used for the next request changes.

**Does it work on macOS or Windows?**
No. It relies on Linux's `/proc` and file locks.

**Is there a GUI?**
[Claude Meter](https://github.com/KrasimirKralev/claude-meter) shows every account's usage in a
desktop widget and carries its own copy of clx. With clx installed, its Active badge follows your
sessions, and picking an account there moves them.

## Uninstall

```bash
./clx/install.sh --uninstall
```

This removes the programs, the hook and its `settings.json` entries, and the `--alias` block. Your
`~/.claude-*` account dirs and logins stay as they are, including any `.credentials.json.prev`;
delete those by hand if you want them gone. No longer have the folder? Download it again as above.

## Contributing

Issues and pull requests are welcome. [CONTRIBUTING.md](https://github.com/KrasimirKralev/clx/blob/main/CONTRIBUTING.md) says how to run the tests:
they use a throw-away `HOME`, fake tokens and no network.

## License

[MIT](LICENSE)
