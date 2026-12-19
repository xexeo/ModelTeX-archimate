![modeltex-archimate logo](logo.png)

# modeltex-archimate - ArchiMate diagrams with TikZ

The ArchiMate layers and relationships (spelling kept as requested; named ModelTeX-archimate). Part of the ModelTeX family of diagram packages (modeltex-bpmn, modeltex-uml, modeltex-base, ...); it uses [modeltex-base](https://github.com/xexeo/ModelTeX-base) for what every package does the same way: nodes, links, routing (straight, curved, orthogonal) and the label keys `label pos`, `label at`, `label align`, `label rotate`.

Status: Work in progress.

Web site: https://xexeo.github.io/ModelTeX-archimate/

Every diagram has two languages: an **easy language** (short commands) and a **TikZ language** (styles and macros on which the easy one is built).

## Source

Everything comes from `modeltex-archimate.dtx` (literate program). `modeltex-archimate.ins` is written by hand; `latex modeltex-archimate.ins` generates `modeltex-archimate.sty`, and `lualatex modeltex-archimate.dtx` typesets the manual.

## Roadmap to 1.0

Version plan for this package (each step is a tagged release; the version number grows by 0.0.1 for fixes between steps):

- **0.1**: ArchiMate layers and element shapes
- **0.2**: relationships and junctions
- **0.3**: viewpoints and layered layout helper
- **0.4**: the full framework grid
- **0.5**: complete manual and examples
- **0.9**: API freeze
- **1.0**: stable release

## Declaration of AI use

This package was written by Claude Sonnet 5.5 (claude-sonnet-5-5) through Claude Code, 2026-12-19; human review pending.

License: LPPL 1.3c.
