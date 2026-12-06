# Yablonsky WordPress UI readability and release discipline
Version: 1.0.0 — 2026-12-07

Applies to YSEO, YPerf, YSec and YMulti. Mandatory acceptance guidance; not authorization for broad refactoring.

## Readability
- Product-owned body text, descriptions, help text, labels and table cells: target 14–16 CSS px; minimum 14 px for ordinary reading. Primary content target 16 px. Secondary nonessential metadata only may use 13 px. Never shrink instructions to fit a row.
- Buttons and form controls: readable text at least 14 px; headings normally 18–24 px; line-height 1.5 for explanatory text.
- Preserve WordPress native controls and user zoom; scope CSS to plugin-owned surfaces. Avoid global admin overrides. Use relative sizing where practical, wrapping and responsive layout instead of smaller text. Normal text contrast target at least 4.5:1.
- Check browser at 100% and 200% zoom, narrow widths, long translations and RTL. No clipped controls or horizontal overflow in ordinary panels. Check AI assistance panels, notices, tables, dialogs, tooltips and settings.
- Fix only verified defects on the current feature surface; do not rewrite unrelated UI, data, permissions, localization or architecture.

## Release synchronization
- Start from current main; inspect divergence before merging. Keep accepted code, main, tag, release notes, installer ZIP, stable tag and checksums synchronized. Never overwrite an existing version with different installer bytes; corrective builds advance PATCH.
- Record accepted artifact SHA-256, source commit, version, Plugin Check and manual regression evidence. A green checker alone is not full regression evidence.
- No GitHub Actions or CI workflows introduced or executed. Use manual/native checks and authorized direct publishing. Preserve branch protection; never force push.
- Follow YABLONSKY_PRODUCT_VERSIONING_CANON_v1.0.0_2026-09-21.md. External MINOR must be 0–99.
- Public documentation contains product-relevant guidance only; do not disclose private correspondence or credentials.
- Before declaring completion, verify main and release coordinates independently and report any blocker or mismatch explicitly.
