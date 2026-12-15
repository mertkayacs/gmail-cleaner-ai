<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/brand/svg/gmail-cleaner-ai-logo-on-dark.svg">
    <img src="docs/brand/svg/gmail-cleaner-ai-logo-on-light.svg" alt="Gmail Cleaner AI" width="320">
  </picture>
</p>

<h1 align="center">Triage thousands of mails by sender.<br>Keep the ones that matter.</h1>

<p align="center">
  Sender-level Gmail cleanup with the LLM of your choice.<br>
  <b>IMAP with App Passwords. Three privacy modes. Undo included.</b>
</p>

<p align="center">
  <a href="CHANGELOG.md"><img alt="Version 0.1.0" src="https://img.shields.io/badge/version-0.1.0-9E3B2E?style=flat-square"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-3b82f6?style=flat-square"></a>
  <a href="https://github.com/mertkayacs/gmail-cleaner-ai/actions/workflows/test.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/mertkayacs/gmail-cleaner-ai/test.yml?branch=master&style=flat-square&label=CI"></a>
  <img alt="Python 3.10+" src="https://img.shields.io/badge/Python%203.10%2B-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="Streamlit" src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white">
  <img alt="33 passing tests" src="https://img.shields.io/badge/tests-33%20passing-2F6B4F?style=flat-square">
  <a href="https://github.com/mertkayacs/gmail-cleaner-ai"><img alt="GitHub stars" src="https://img.shields.io/github/stars/mertkayacs/gmail-cleaner-ai?style=flat-square&logo=github&color=8A6D3B"></a>
</p>

<p align="center">
  <a href="#quick-start"><img alt="Quick start" src="https://img.shields.io/badge/Quick%20start-9E3B2E?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0Ij48ZyBmaWxsPSJub25lIiBzdHJva2U9IiNmZmZmZmYiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCIgc3Ryb2tlLXdpZHRoPSIyIj48cGF0aCBkPSJNMTIgMTV2NXMzLjAzLS41NSA0LTJjMS4wOC0xLjYyIDAtNSAwLTUiLz48cGF0aCBkPSJNNC41IDE2LjVjLTEuNSAxLjI2LTIgNS0yIDVzMy43NC0uNSA1LTJjLjcxLS44NC43LTIuMTMtLjA5LTIuOTFhMi4xOCAyLjE4IDAgMCAwLTIuOTEtLjA5Ii8%2BPHBhdGggZD0iTTkgMTJhMjIgMjIgMCAwIDEgMi0zLjk1QTEyLjg4IDEyLjg4IDAgMCAxIDIyIDJjMCAyLjcyLS43OCA3LjUtNiAxMWEyMi40IDIyLjQgMCAwIDEtNCAyeiIvPjxwYXRoIGQ9Ik05IDEySDRzLjU1LTMuMDMgMi00YzEuNjItMS4wOCA1IC4wNSA1IC4wNSIvPjwvZz48L3N2Zz4%3D&logoColor=white"></a>
  <a href="CHANGELOG.md"><img alt="Changelog" src="https://img.shields.io/badge/Changelog-1E2A38?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0Ij48ZyBmaWxsPSJub25lIiBzdHJva2U9IiNmZmZmZmYiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCIgc3Ryb2tlLXdpZHRoPSIyIj48cGF0aCBkPSJNMTUgMTJoLTUiLz48cGF0aCBkPSJNMTUgOGgtNSIvPjxwYXRoIGQ9Ik0xOSAxN1Y1YTIgMiAwIDAgMC0yLTJINCIvPjxwYXRoIGQ9Ik04IDIxaDEyYTIgMiAwIDAgMCAyLTJ2LTFhMSAxIDAgMCAwLTEtMUgxMWExIDEgMCAwIDAtMSAxdjFhMiAyIDAgMSAxLTQgMFY1YTIgMiAwIDEgMC00IDB2MmExIDEgMCAwIDAgMSAxaDMiLz48L2c%2BPC9zdmc%2B&logoColor=white"></a>
  <a href="SECURITY.md"><img alt="Security" src="https://img.shields.io/badge/Security-1E2A38?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0Ij48ZyBmaWxsPSJub25lIiBzdHJva2U9IiNmZmZmZmYiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCIgc3Ryb2tlLXdpZHRoPSIyIj48cGF0aCBkPSJNMjAgMTNjMCA1LTMuNSA3LjUtNy42NiA4Ljk1YTEgMSAwIDAgMS0uNjctLjAxQzcuNSAyMC41IDQgMTggNCAxM1Y2YTEgMSAwIDAgMSAxLTFjMiAwIDQuNS0xLjIgNi4yNC0yLjcyYTEuMTcgMS4xNyAwIDAgMSAxLjUyIDBDMTQuNTEgMy44MSAxNyA1IDE5IDVhMSAxIDAgMCAxIDEgMXoiLz48cGF0aCBkPSJtOSAxMiAyIDIgNC00Ii8%2BPC9nPjwvc3ZnPg%3D%3D&logoColor=white"></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/readme/hero-dark.webp">
    <img src="docs/assets/readme/hero-light.webp" alt="Gmail Cleaner AI Streamlit setup screen with a Gmail account list, LLM provider and model selectors and an API key field" width="960">
  </picture>
</p>

Gmail Cleaner AI is a self-hosted tool that cleans up Gmail accounts by sender. It reads mail metadata over IMAP with App Passwords, asks an LLM you choose to classify the top senders, and writes editable allowed and disallowed lists for each account. You review the lists, then the tool applies labels and moves the unwanted mail to Trash. A Streamlit interface and the triage.py command line cover the same steps.

<p align="center">
  <a href="https://github.com/mertkayacs/gmail-cleaner-ai/graphs/contributors"><img src="https://contrib.rocks/image?repo=mertkayacs/gmail-cleaner-ai" alt="Avatars of the people who contributed to Gmail Cleaner AI"></a>
</p>

---

## Sponsors

Want to support us? For sponsorship inquiries: **[founders@eschatialabs.com](mailto:founders@eschatialabs.com?subject=Sponsorship%20inquiry%3A%20Gmail%20Cleaner%20AI)**

We need your support to share this work with the world.

<a href="mailto:founders@eschatialabs.com?subject=Sponsorship%20inquiry%3A%20Gmail%20Cleaner%20AI"><img src="https://raw.githubusercontent.com/EschatiaLabs/.github/main/assets/sponsor/your-logo-en.svg" alt="Your logo here" width="240" height="80"></a>

## Why Gmail Cleaner AI

Four design choices shape how the tool treats your mail.

|  |  |
|---|---|
| <img src="docs/assets/readme/icons/list-filter.svg" width="18" height="18" alt=""> **Classify senders once** | The tool classifies senders and applies each decision to all of their mail. The top 200 senders are classified by default and the long tail stays untouched until you run it again. |
| <img src="docs/assets/readme/icons/key-round.svg" width="18" height="18" alt=""> **Your model, your key** | Any provider LiteLLM supports works: Anthropic, OpenAI, Gemini, Groq, Ollama and local OpenAI-compatible servers. Set `LLM_MODEL` and the matching key in [.env](.env.example). |
| <img src="docs/assets/readme/icons/eye-off.svg" width="18" height="18" alt=""> **Choose what the model sees** | By default the model sees the sender and sample subjects. Sender-only mode sends less, and an opt-in mode adds the first lines of the body and skips senders that match security patterns. |
| <img src="docs/assets/readme/icons/undo-2.svg" width="18" height="18" alt=""> **Recoverable cleanups** | Disallowed mail moves to Trash, where Gmail keeps it for 30 days. `triage.py undo` restores the last apply, and history snapshots save and restore your decisions. |

## A quick tour

<table>
  <tr>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/assets/readme/tour/setup-dark.webp">
        <img src="docs/assets/readme/tour/setup-light.webp" alt="Gmail Cleaner AI setup card with an account list, provider and model selectors and an API key field">
      </picture>
      <h3>Setup screen</h3>
      Add Gmail accounts, pick a provider and model, and save the API key.
    </td>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/assets/readme/tour/help-dark.webp">
        <img src="docs/assets/readme/tour/help-light.webp" alt="Terminal output of triage.py --help listing the ten subcommands">
      </picture>
      <h3>Command line</h3>
      triage.py has ten subcommands, from inventory to history-restore.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/assets/readme/tour/classifier-dark.webp">
        <img src="docs/assets/readme/tour/classifier-light.webp" alt="Code card of lib/classifier.py with the LiteLLM completion call and retry loop">
      </picture>
      <h3>The classifier</h3>
      A failed LLM call is retried up to three times with growing pauses before the last error is raised.
    </td>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/assets/readme/tour/tests-dark.webp">
        <img src="docs/assets/readme/tour/tests-light.webp" alt="Terminal output of pytest -v listing ten passing classifier and apply tests">
      </picture>
      <h3>Test suite</h3>
      A verbose run of the classifier and apply tests, ten of the 33 in the suite.
    </td>
  </tr>
</table>

<p align="center"><sub>The setup screen and the terminal cards come from local runs. Code cards show the files as they are in the repository.</sub></p>

## Features

**Triage**

- Reads sender, subject and headers for every mail in an account over IMAP.
- Classifies the top senders through LiteLLM, with retry and backoff.
- Three category sources: a 12-category preset, a schema the LLM drafts for your inbox, or plain keep and trash.
- Re-classifies a selected subset while every other sender keeps its decision.

**Apply and recover**

- Applies labels and moves disallowed mail to Trash, with a dry run that prints every action first.
- Restricts an apply to chosen categories.
- Exports a Gmail filter XML so future mail routes without more LLM calls.
- Saves, lists, restores and deletes history snapshots.

**Interface**

- Single-page Streamlit app with eleven provider presets and a cost preview before classifying.
- Settings export and import to move your classify configuration between machines.
- Command line with ten subcommands, from inventory to history-restore.

## Quick start

```sh
git clone https://github.com/mertkayacs/gmail-cleaner-ai
cd gmail-cleaner-ai
bash install.sh
# edit .env: LLM_MODEL, the matching API key and your Gmail accounts
python3 triage.py inventory <account>
python3 triage.py analyze <account>
streamlit run app.py
```

Review `allowed.txt` and `disallowed.txt` under `data/<account>/`, then run `python3 triage.py apply <account> --dry-run` before the live apply.

### Requirements

- Python 3.10 or newer. CI runs Python 3.11 and 3.12.
- An LLM provider key, or Ollama running locally.
- A Gmail App Password per account (needs 2-Step Verification), created at myaccount.google.com/apppasswords.

## FAQ

<details>
<summary><b>Does my mail body go to the LLM?</b></summary>

By default the model receives the sender and up to three sample subjects. The body stays in Gmail unless you turn on the opt-in mode that adds the first lines of each body.
</details>

<details>
<summary><b>Can I undo a cleanup?</b></summary>

Yes. `python3 triage.py undo <account>` moves the trashed senders of the last apply from Trash back to All Mail.
</details>

<details>
<summary><b>Which models work?</b></summary>

Any model LiteLLM supports. Local servers use the `openai/` prefix with `LLM_BASE_URL`, and Ollama uses `ollama/`.
</details>

<details>
<summary><b>Do I need a Google Cloud project?</b></summary>

No project is needed. The tool signs in over IMAP with an App Password.
</details>

## Documentation

- [Changelog](CHANGELOG.md)
- [Design spec](specs/2026-05-08-design.md)
- [Security policy](SECURITY.md)

## Development

```sh
pip install -r requirements-dev.txt
python3 -m pytest tests/
```

The suite has 33 tests covering apply, classifier retry, filter export, helpers, undo and history.

## Contributing and security

Open an issue with a clear reproduction before sending a pull request. Report security problems as described in [SECURITY.md](SECURITY.md).

New here? Pick an issue labelled [good first issue](https://github.com/mertkayacs/gmail-cleaner-ai/labels/good%20first%20issue) or [help wanted](https://github.com/mertkayacs/gmail-cleaner-ai/labels/help%20wanted) and read [CONTRIBUTING.md](CONTRIBUTING.md) first.

If Gmail Cleaner AI is useful to you, a ⭐ helps other people find it.

## License

[MIT](LICENSE). Photos behind the screenshots are credited in [docs/assets/readme/CREDITS.md](docs/assets/readme/CREDITS.md).

**More from [Mert Kaya](https://mertkayacs.com/?utm_source=github&utm_medium=readme&utm_campaign=gmail-cleaner-ai-repo&utm_content=more-from) and [Eschatia Labs](https://eschatialabs.com/?utm_source=github&utm_medium=readme&utm_campaign=gmail-cleaner-ai-repo&utm_content=more-from):** [Deixis](https://github.com/EschatiaLabs/Deixis), [ReevesAgents](https://github.com/mertkayacs/reevesagents), [xdfdet](https://github.com/mertkayacs/xdfdet), [postkitty](https://github.com/mertkayacs/postkitty), [Ultra Mod](https://github.com/mertkayacs/ultramod), [JevAlt](https://github.com/mertkayacs/jevalt).

[![views](https://hits.sh/github.com/mertkayacs/gmail-cleaner-ai.svg?view=today-total&style=flat-square&label=views&color=9E3B2E&labelColor=1E2A38)](https://github.com/mertkayacs/gmail-cleaner-ai)

---

<sub>Like this project? [Become a sponsor](mailto:founders@eschatialabs.com?subject=Sponsorship%20inquiry%3A%20Gmail%20Cleaner%20AI) and see your company or product here.</sub>
