# Repo docs standard

One layout for the non-code files in every active repo under `mellonbot`, `mell0Z-OS` and `industries-direct`. Approved 2026-12-09.

## README.md

Every repo has a root `README.md`. The exception is this repo, where `profile/README.md` is the org profile.

Sections, in this order for a new README:

1. `# <repo name>`, then one sentence on what it is and who it is for.
2. `## Status`: live / building / planned / retired, plus the live URL or host.
3. `## How it fits`: the system diagram (Mermaid) and related repos.
4. `## Layout`: a table or list of the main paths.
5. `## Run` / `## Develop`.
6. `## Deploy` / `## Install`, or a link to `docs/runbooks/deploy.md`.
7. `## Operations`: optional (backups, alerts, known limits).
8. `## Docs`: an index of `docs/`, the agent file and other root docs.
9. `## Rules` / `## License`: optional.

| Repo kind (topic `kind-*`) | Required sections |
| --- | --- |
| site, app, lab | 1, 2, 3, 4, 5, 6, 8 |
| docs, infra, backup, template | 1, 2, 4, 8 |

A lab README also keeps the lab template block (Layout, Edge contract, Commands, License). See [LAB-STANDARDS.md](https://github.com/mellonbot/melltron.build/blob/main/LAB-STANDARDS.md).

An existing README conforms once it has the required sections. Extra sections between them are fine, so long READMEs do not have to be reshuffled.

Write only what the code and existing docs say. Put anything unknown in a TODO in the pull request, not as a guess in the README.

## Root files

- `README.md`: required.
- Agent instruction files (`CLAUDE.md`, `AGENTS.md`, `GROK.md`, `.github/copilot-instructions.md`): keep them where they are. The README links to them.
- `LICENSE`, `PRODUCT.md`, `DESIGN.md`: optional, at the root.
- No other loose doc files at the root. Deploy and setup notes move to `docs/runbooks/`.

## docs/

```
docs/
  README.md            index, once docs/ has more than about 3 files
  superpowers/         specs/, plans/, handoffs/ from the superpowers skills. Kept in place, never moved.
  specs/  plans/       dated design specs and plans in repos that do not use superpowers/ (AC)
  runbooks/            deploy, restore, setup, network maps
  decisions/  proposals/
  diagrams/            Mermaid diagrams too big to sit inline
  assets/              images that docs embed
```

Repo-specific folders that already exist stay where they are (AC `history/`, `build-notes/`, `critiques/`, `generated/`; switchboard-product `mockups/`; homelab `runbooks/` at the root). Name files `YYYY-MM-DD-<topic>.md` for dated docs and `<topic>.md` for living ones.

`docs/` in a site repo can be site content (for example erektor.support-website serves `docs/*.html`). Leave it alone.

## Diagrams

- **Mermaid in Markdown is the default**: a fenced `mermaid` block, inline in the README or in `docs/diagrams/<topic>.md`.
- Under every diagram, put one line: `Last checked: YYYY-MM-DD against <file>`, naming the code or config it was checked against.
- A screen layout or mockup that Mermaid cannot draw faithfully stays as a text block. Say so under it.
- No image-only diagrams (SVG/PNG exports, .drawio, .excalidraw). If an image is needed, keep its source next to it.
- Dated specs, plans and history notes are records of their day. Their diagrams are not converted or re-checked.

## Changes

Small fixes (a wrong command, a renamed repo) go straight to the default branch. A restructure goes through one pull request per repo.
