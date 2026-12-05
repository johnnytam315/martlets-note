# Martlet's Note

A prototype corporate-action distiller: public exchange announcements from the
**Australian Securities Exchange (ASX)**, **New Zealand Exchange (NZX)** and
**HKEX (HKEXnews, 披露易)** are read by a deterministic pipeline and republished
as short, plain table rows — each row links to the exchange original, and each
event drills down to the same information rendered as an **ISO 15022 MT564**
corporate-action notification.

- Live demo: **https://johnnytam315.github.io/martlets-note/**
- Plain-language intro: `about.html` · Event-type coverage: `coverage.html`

## What this repository contains

This repository is the **published static site only**: HTML pages and generated
JSON/text data (`data/`). The harvesting and distillation pipeline lives
separately and is not part of this site's serving path.

## What this site is not

- **Not** ISO certified; the MT564 messages demonstrate our output format and are
  **not transmission-ready**.
- **Not** affiliated with ASX Limited, NZX Limited, HKEX, SWIFT, or any exchange
  or custodian.
- We **link to exchange originals** — we do not host or sell exchange documents.
- Information is provided for research/educational use, **at your own risk**, and
  is not investment advice.

Values are never rounded, normalised or tidied: amounts, rates and ratios appear
exactly as the issuer's announcement states them. Where the pipeline could not
read a value with confidence, the event is labelled **for review** rather than
guessed.
