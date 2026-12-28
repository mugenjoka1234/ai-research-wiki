# PII controls

This directory holds PII-scrub support files. It is skipped by lint's schema pass.

- `blocklist.txt` — one identifier per line; the stage-2 regex gate fails candidate content containing an entry.

Scrub rules live in the wiki root `CLAUDE.md`. Nothing in `wiki/` may contain personal emails, phone numbers, home addresses, or non-public individual names. This wiki's sources are public research; keep it that way.
