![idef-magic logo](logo.png)

# idef-magic - IDEF diagrams (IDEF0, IDEF1X, IDEF3 and the rest of the family) with TikZ

The whole IDEF collection. Part of the *-magic* family of diagram packages (bpmnx, uml-magic, base-magic, ...); it uses [base-magic](https://github.com/xexeo/base-magic) for what every package does the same way: nodes, links, routing (straight, curved, orthogonal) and the label keys `label pos`, `label at`, `label align`, `label rotate`.

Status: Work in progress.

Web site: https://xexeo.github.io/idef-magic/

Every diagram has two languages: an **easy language** (short commands) and a **TikZ language** (styles and macros on which the easy one is built).

## Source

Everything comes from `idef-magic.dtx` (literate program). `idef-magic.ins` is written by hand; `latex idef-magic.ins` generates `idef-magic.sty`, and `lualatex idef-magic.dtx` typesets the manual.

## Declaration of AI use

This package was written by Claude Sonnet 5.5 (claude-sonnet-5-5) through Claude Code, 2026-12-19; human review pending.

License: LPPL 1.3c.
