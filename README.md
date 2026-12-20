![modeltex-archimate logo](logo.png)

# modeltex-archimate — ArchiMate 3.2 Diagrams with TikZ

Open Group ArchiMate 3.2 enterprise architecture diagrams for LaTeX and TikZ, built on [modeltex-base](https://github.com/xexeo/ModelTeX-base).

Status: **v0.5.0** — All 7 ArchiMate 3.2 layers (Business, Application, Technology, Motivation, Strategy, Physical, and Implementation & Migration), normative corner icons, 3D nodes & plateaus, `\ArchiAnd`/`\ArchiOr` junctions, automatic background layer/group containers (`\ArchiLayer`, `\ArchiGroup`), 11 typed ArchiMate relationships, and 6 verified viewpoints (**Layered**, **Application Usage**, **Goal & Requirements Realization**, **Capability & Value Stream**, **Physical**, and **Implementation & Migration**).

Web site: https://xexeo.github.io/ModelTeX-archimate/

## Sequential Roadmap to v1.0.0

- **0.1.0 (done):** Core 3 layers (Business, Application, Technology), corner icons, 3D Technology Node, `\ArchiLayer` / `\ArchiGroup`, 10 relationships, **Layered** & **Application Usage** viewpoints.
- **0.2.0 (done):** Motivation Layer (Stakeholder, Driver, Assessment, Goal, Outcome, Principle, Requirement, Constraint, Value), `\ArchiInfluence`, & **Goal/Requirements Realization** viewpoint.
- **0.3.0 (done):** Strategy Layer (Resource, Capability, Value Stream, Course of Action) & **Capability & Value Stream** viewpoint.
- **0.4.0 (done):** Physical Layer (Equipment, Facility, Distribution Network, Material) & **Physical** viewpoint.
- **0.5.0 (current):** Implementation & Migration Layer (Work Package, Deliverable, Implementation Event, Plateau, Gap), `\ArchiAnd`/`\ArchiOr` junctions, & **Migration** viewpoint.
- **0.6.0:** Detailed Business & Application viewpoints (Organization, Process Cooperation, Application Cooperation, Information Structure).
- **0.7.0:** Technology viewpoints & AND/OR junctions.
- **0.8.0:** Open Group ArchiMate Model Exchange XML importer.
- **0.9.0:** Full pdfLaTeX/LuaLaTeX test matrix & API freeze.
- **1.0.0:** Complete ArchiMate 3.2 viewpoint coverage.

## Source & Build

Everything comes from one heavily commented literate source, `modeltex-archimate.dtx`:

```bash
latex modeltex-archimate.ins
lualatex modeltex-archimate.dtx
```

License: LPPL 1.3c. Author: Geraldo Xexéo (Programa de Engenharia de Sistemas e Computação, COPPE, Universidade Federal do Rio de Janeiro).
