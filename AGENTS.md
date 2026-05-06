# AGENTS.md

## Cursor Cloud specific instructions

This is a **content-only repository** (a curated list of programming tutorials). There is no application to build or run — the entire product is `README.md`.

### Lint / Test

The only automated check is link validation using the `awesome_bot` Ruby gem:

```
awesome_bot README.md --allow-redirect
```

This checks all URLs in `README.md` for broken links (404s, timeouts, etc.). Some failures are expected due to external sites going down or returning 403 for bot traffic (e.g. medium.com, towardsdatascience.com).

Result files are written to the working directory: `ab-results-README.md.json`, `ab-results-README.md-filtered.json`, `ab-results-README.md-markdown-table.json`. These are gitignored by convention and should not be committed.

### Dependencies

- **Ruby** (system package) and the **awesome_bot** gem (`gem install awesome_bot`).
- The `.travis.yml` specifies Ruby 2.4.1, but `awesome_bot` works fine with modern Ruby (3.x).

### Contributing

See `CONTRIBUTING.md` for the format and guidelines when adding tutorials.
