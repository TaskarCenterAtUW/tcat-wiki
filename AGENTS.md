<!-- @format -->

# TCAT Wiki Agent Guide

TCAT Wiki is a Zensical documentation site for Taskar Center for Accessible Technology transportation-accessibility projects. Markdown under `docs/` is organized by topic; its directory hierarchy drives generated navigation. This is the repository-wide operational index. The detailed, task-specific sources below are authoritative for their scopes.

## Non-negotiable rules

- Use uv for Python: `uv sync` installs the locked environment, and `uv run` runs a command in it. Change dependencies with `uv add` or `uv remove`, not `uv pip` or pip, and commit `pyproject.toml` and `uv.lock` together.
- Change source files only. Never edit generated `site/`, `human-docs/`, `agent-docs/`, `zensical.build.toml`, or `docs/assistant/dispatch.md`; regenerate the latter with `uv run python utilities/akb_generate_dispatch.py`.
- Keep changes narrow. Use the smallest relevant existing validation; do not add tooling or fix unrelated issues.
- `CHANGELOG.md` is the only update-tracking record. Record versioned release entries only, and do not create or use Git tags or GitHub releases for update tracking. Use [.agents/skills/update-changelog/SKILL.md](.agents/skills/update-changelog/SKILL.md).

## Route work to the canonical guidance

| Work | Source of truth |
|------|-----------------|
| Workspace and generated-file rules | [.agents/instructions/main.instructions.md](.agents/instructions/main.instructions.md) |
| Markdown structure, tone, page types, links, and screenshots | [.agents/instructions/content-style.instructions.md](.agents/instructions/content-style.instructions.md) and [templates/content/README.md](templates/content/README.md) |
| WCAG 2.2 AA authoring | [.agents/instructions/a11y.instructions.md](.agents/instructions/a11y.instructions.md) |
| Assistant Knowledge Base (AKB) contract | [docs/assistant/schema.md](docs/assistant/schema.md) |
| AKB transcript ingestion, review, or stub expansion | [.agents/skills/](.agents/skills/) |
| Screenshot processing and insertion | [.agents/skills/insert-image/SKILL.md](.agents/skills/insert-image/SKILL.md) |
| Human contribution workflow and detailed authoring procedures | [CONTRIBUTING.md](CONTRIBUTING.md) |

For substantive guides, preserve human subject-matter meaning. Improve only verified structure, clarity, consistency, and proofreading; do not invent facts, UI behavior, prerequisites, or outcomes.

## Authoring and navigation

- Place content in the appropriate `docs/<topic>/` subtree. Guides live beside their topic overview, not in `guides/` subdirectories.
- Guide pages need frontmatter `title:` and suitable `tags:`. Supported guide types are `Guide`, `User Manual`, and `Tutorial`; supported audience/product tags are listed in the content-style guidance.
- Use relative links. Add abbreviations to `includes/abbreviations.md`; the snippets plugin inserts them site-wide.
- For new or moved pages, run `uv run python utilities/generate_guides_lists.py` and `uv run python utilities/generate_nav.py` from `utilities/`.
- Preserve both `nav-item.html`/`extra.css` visual ordering and `extra.js` (`sortNavByOrder`) semantic ordering when changing `nav_order` behavior.
- The content-style guidance defines guide-list exclusions and the required opening wording and generated-list behavior for tutorials and user manuals.

## Build, preview, and validation

The deploy uses a human Zensical layer and an agent raw-Markdown layer. [utilities/build_site.py](utilities/build_site.py) prepares both, filters non-published AKB pages from the human layer, checks filtered-page links, regenerates dispatch, strips agent-irrelevant syntax, and overlays agent Markdown. A published page must not link to a stub, draft, archived, or `assistant/support/` page.

Do not serve directly from committed `zensical.toml`; it exposes non-deployed AKB content. Use the deploy-parity wrapper:

```powershell
.\utilities\serve.ps1
```

Equivalent build commands are `uv run python utilities/build_site.py`, `uv run python utilities/build_site.py --build`, and `uv run python utilities/build_site.py --serve`. The preview does not live-reload `docs/` changes; restart it. Generated artifacts are ignored and must not be committed.

Use `utilities/run-utils.ps1` for the complete established workflow, or targeted commands as needed:

```powershell
cd utilities
uv run python generate_guides_lists.py
uv run python generate_nav.py
uv run python check_links.py --internal
uv run python check_links.py --external --no-cache
```

External-link results are cached for 12 hours; `--no-cache` bypasses the cache. `run-utils.ps1` supports `-TestsOnly`, `-SkipTests`, `-SkipInternalLinksCheck`, `-SkipExternalLinksCheck`, and `-NoCache`; `-SkipExternalLinksCheck` and `-NoCache` are mutually exclusive. Python utility tests (including for `generate_guides_lists.py`, `generate_nav.py`, and `check_links.py`) run with `uv run python -m pytest utilities -q`, and on every push to a pull request; the `run-utils.Tests.ps1` self-check requires Pester v5+.

## Specialized workflows

- **Screenshots:** `utilities/process_screenshot.py` converts sources to lossless AVIF and creates near-lossless `-light.avif` and `-dark.avif` variants. Use Windows paths in commands, forward slashes in Markdown, equivalent alt text, and `#only-light`/`#only-dark` fragments. See the insert-image skill and [CONTRIBUTING.md](CONTRIBUTING.md).
- **AKB:** The schema governs paths, metadata, headings, status, links, and behavior. Transcript ingestion must propose evidence-grounded changes and receive explicit approval before edits. `dispatch.md` is generated inventory, never an authoring source.

## Version control and project map

Use Semantic Versioning: major for breaking structure/navigation changes or major upgrades; minor for substantial new documentation or rework; patch for corrections and small updates. Use scoped Conventional Commits (for example, `feat(docs-accessmap): add user manual page`) and, when available, branches named `type/scope/<work-item-number>-short-description`. The normal flow is feature branch, conventional commit, and pull request to `main`.

Primary content areas are `docs/accessmap/`, `docs/aviv-scoutroute/`, `docs/opensidewalks/`, `docs/os-connect/`, `docs/rapid/`, `docs/tdei/`, `docs/walksheds/`, and `docs/workspaces/`. `docs/resources/` holds assets; `local-storage/` is ignored temporary storage; `utilities/` holds generation, validation, and reporting tools. Key configuration and customization sources are `zensical.toml`, `includes/abbreviations.md`, `docs/stylesheets/extra.css`, and `overrides/main.html`.

For PDF, DOCX, PPTX, XLSX, HTML, CSV, JSON, XML, or ZIP input, use `markitdown`; write large temporary conversions under `local-storage/`:

```powershell
uv run --with 'markitdown[all]' python -c "from markitdown import MarkItDown; r = MarkItDown().convert('path/to/file'); print(r.text_content)"
```

Use the official [Zensical documentation](https://zensical.org/) for external framework reference.
