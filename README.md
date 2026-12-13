# ICED

**I**nterval **C**apture & **E**xport of **D**ata: managing and recording temperature data from an Elitech RC-5 USB logger.

## Status

- [x] Repo created
- [ ] Reset logger and verify 2-hour run (see [docs/01-reset-and-verify.md](docs/01-reset-and-verify.md))
- [ ] Export first dataset to `data/`
- [ ] Script to convert ElitechLog exports to tidy CSV
- [ ] Plot and summary report

## Layout

- `docs/` runbooks
- `data/` exported logger files (CSV/PDF)

## Preview this README with GRIP

This project is GRIP enabled (GitHub Readme Instant Preview).

```
python3 -m venv .venv && source .venv/bin/activate
pip install grip
grip            # renders README.md at http://localhost:6419
grip docs/01-reset-and-verify.md
```

For higher rate limits, set a GitHub personal access token: `export GRIP_TOKEN=...` (or use `grip --user USER --pass TOKEN`).
