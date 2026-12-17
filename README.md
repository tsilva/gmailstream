<p align="center">
  <img src="https://raw.githubusercontent.com/tsilva/gmailstream/main/logo.png" alt="gmailstream" width="512"/>
  <br />
  <!-- repo-tagline:start -->
  <strong>📧 Download Gmail messages matching your filters to local files 📥</strong>
  <!-- repo-tagline:end -->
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
