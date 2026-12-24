# Contributing

Bug reports and small, focused pull requests are welcome.

## Before you report

- Run `clx --status` and read the last lines of `~/.claude/clx-handoff.log`.
- **Remove e-mail addresses** from anything you paste. Never paste `.credentials.json` or a token.
- Security problems go through [SECURITY.md](SECURITY.md), not a public issue.

## Run the tests

Python 3, bash and `script` (from util-linux, for `test-install.sh`). The tests use a throw-away `HOME`, fake tokens and no network:

```bash
python3 test/test-dead-auth.py   # a dead login is never a launch choice or a hand-off target
python3 test/test-no-5h.py       # decisions when the server reports no 5-hour window
python3 test/test-move.py        # clx-move
python3 test/test-launch.py      # which account a launch picks when every one is spent
python3 test/test-security.py    # one check per fixed security finding
bash    test/test-install.sh     # install, first launch, second account, folder trust, uninstall
```

## Rules for a change

- No third-party dependencies.
- A fix comes with a test that fails without it.
- clx never prints, logs or copies a token anywhere new, and sends one to Anthropic only.
