<p align="center">
  <img src="https://raw.githubusercontent.com/tsilva/gmailstream/main/logo.png" alt="gmailstream" width="512"/>
  <br />
  <!-- repo-tagline:start -->
  <strong>📧 Download Gmail messages matching your filters to local files 📥</strong>
  <!-- repo-tagline:end -->
</p>

<p align="center">
  <a href="https://github.com/tsilva/gmailstream/actions/workflows/ci.yml?query=branch%3Amain"><img src="https://img.shields.io/github/actions/workflow/status/tsilva/gmailstream/ci.yml?branch=main&amp;label=CI" alt="CI workflow status on main" /></a>
  <a href="https://pypi.org/project/gmailstream/"><img src="https://img.shields.io/pypi/v/gmailstream?label=PyPI" alt="Latest gmailstream version on PyPI" /></a>
  <a href="https://github.com/tsilva/gmailstream/blob/main/pyproject.toml"><img src="https://img.shields.io/badge/Python-%E2%89%A53.12-blue" alt="Python 3.12 or newer" /></a>
  <a href="https://github.com/tsilva/gmailstream/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue" alt="MIT license" /></a>
</p>

Gmailstream saves matching Gmail messages or attachments to disk. Each named profile keeps its own search, download mode and destination. Later runs fetch new matches.

## Export a small batch

Use Python 3.12 or later and uv. [Create a Google OAuth client](https://github.com/tsilva/gmailstream/blob/main/docs/credentials-guide.md) and keep its `credentials.json`, OAuth tokens and exported mail private.

```sh
git clone https://github.com/tsilva/gmailstream.git
cd gmailstream
uv tool install .
gmailstream profiles init receipts
```

Choose the credentials file, a narrow Gmail search such as `has:attachment newer_than:7d`, a private output folder and full-message mode. Authorize the intended account.

```sh
gmailstream --profile receipts
```

For each match, open the dated folder under your destination to find `message.eml`, `metadata.json` and any attachments.

[Profiles, date filters and attachment mode](https://github.com/tsilva/gmailstream/blob/main/docs/guide.md)

## License

[MIT License](https://github.com/tsilva/gmailstream/blob/main/LICENSE).
