# Changelog

Downloads are on the [releases page](https://github.com/KrasimirKralev/clx/releases).

## 1.0.1 (2026-11-16)

- Session clean-up copies nothing back when the launch record is missing or damaged.
- `clx-move` retries a session whose refreshed login is not saved yet.
- `--uninstall` cuts the `.bashrc` alias only when every marker pairs up.

## 1.0.0 (2026-11-16)

First release.

- Start Claude Code on the account with the most room.
- Move a running session to the next account at the usage threshold, by hook and watcher.
- Share one setup across accounts; park an account; move sessions by hand with `clx-move`.
- Fixes from the security review before release, each with a test.
