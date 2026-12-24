# Security policy

clx handles the OAuth logins of your Claude accounts, so security reports are welcome and taken seriously.

## Reporting a vulnerability

Report it privately through GitHub: **Security → Report a vulnerability** on this repository. Please don't open a public issue for it.

Please include:
- what an attacker controls and what they gain
- the file and line, or the steps to reproduce
- your clx version (the `CLX_VERSION` line near the top of `clx`)

You'll get an answer within a week. Fixes are released as a new tag, with a note in the release.

## What clx touches

- **Network:** only `GET https://api.anthropic.com/api/oauth/usage`, with each account's own token. clx never refreshes or sends a token anywhere else.
- **Files:**
  - `~/.claude/cc.json`, `cc-usage-cache.json`, `cc-usage.lock`, `active-account.json`,
    `clx-handoff.log` and `.cc-handoff-post-tool.*.stamp` (when the hook runs outside a clx session)
  - backups beside what it replaces: `*.pre-clx` (then `*.pre-clx.2`, `.3`, …), `settings.json.bak-clx-<date>`,
    `.bashrc.bak-clx-<date>` and `~/.local/bin/*.bak-<date>`
  - `~/.claude.json`: when a session ends, folders it added are copied back
  - the account dirs `~/.claude-*`: it adds symlinks and its own `.claude.json` keys, and keeps `.credentials.json.prev`, the login a heal replaced (0600)
  - `~/.clx-sessions/<pid>`: one dir per running session
  - `~/.local/bin/{clx,clx-move,cm-login}` and `~/.claude/hooks/cc-handoff.sh`, through `install.sh`
  - `~/.claude/settings.json` and, with `--alias`, `~/.bashrc`, through `install.sh`. Both are backed up first.
  - Files clx writes are `0600`; `~/.claude.json` and `~/.bashrc` keep the mode they have. Exceptions: the
    `.bak-*` backups and anything moved aside as `*.pre-clx` keep the mode of their source, the hook's stamp
    files (a timestamp) follow your umask, and `install.sh` installs the programs and the hook `0755`.
- **Processes:** one small watcher per running session (`clx --heal-watch`). It exits when the session ends.

## Supported versions

Only the latest release gets fixes.
