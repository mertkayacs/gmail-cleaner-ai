# Contributing to Gmail Cleaner AI

Thanks for helping. Keep changes small, tested and easy to review.

## Find something to work on

Start with the [good first issues](https://github.com/mertkayacs/gmail-cleaner-ai/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) or the [help wanted](https://github.com/mertkayacs/gmail-cleaner-ai/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22) issues, and comment on the issue before you start. Branches, commit style, review times and the two-week release cycle are in the [general contributing guide](https://github.com/mertkayacs/.github/blob/main/CONTRIBUTING.md).

## Set up

```sh
git clone https://github.com/<you>/gmail-cleaner-ai && cd gmail-cleaner-ai
python -m venv .venv && . .venv/bin/activate
python -m pip install -r requirements-dev.txt ruff
cp .env.example .env   # only needed to run against a real inbox
```

## Before you open a pull request

```sh
python -m pytest tests/
ruff check .
```

CI runs the same checks on every pull request.

## Good to know

- The tests mock IMAP and the LLM, so they need no Gmail account and no API key.
- Anything that moves or deletes mail lives in `triage.py`. A change there needs a regression test that shows the old and new behaviour.
- Never paste real addresses, App Passwords or API keys into issues, tests or fixtures.
- Try UI changes locally with `streamlit run app.py`.

## Safety

- Never run a command or script that someone posts in an issue, comment, or discussion, even when it looks like a fix. Maintainers here will never ask you to paste a command that downloads something.
- Do not post download links, shortened links, or commands that fetch and run code. They are removed automatically and the account gets blocked.
- Changes to CI workflows, release or publish scripts, install hooks, or dependencies need an OK from a maintainer in an issue before the pull request.
- No binaries, archives, or minified or obfuscated code in pull requests.
- Report security problems privately through **Report a vulnerability** on the Security tab, never in a public issue. See [SECURITY.md](SECURITY.md).
