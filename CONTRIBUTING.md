---
title: Contributing
tags:
    - Guide
    - Internal
    - Developer
---

<!-- @format -->

## Contributing

This guide explains how to contribute to the TCAT Wiki.

Note that, while minor external contributions are welcome, this guide is primarily intended for use by TCAT/GS staff.

_For a list of all guides on the TCAT Wiki, refer to the [Guides List](https://taskarcenteratuw.github.io/tcat-wiki/guides-list/)._

---

### Version Control & Workflow

This project follows standardized version control conventions:

#### Semantic Versioning

The TCAT Wiki uses [Semantic Versioning](https://semver.org/) (MAJOR.MINOR.PATCH):

- **Major (X.0.0)**:
    - Core: New major features or upgrades
    - Docs: Changes to structure/navigation that break external links
- **Minor (0.X.0)**:
    - Core: Significant changes to core features
    - Docs: New documentation or major reworks
- **Patch (0.0.X)**:
    - Core: Minor fixes, fixing typos, completing chores
    - Docs: Small updates, fixing typos, adding images

#### Conventional Commits

Commits follow [Conventional Commits](https://www.conventionalcommits.org/) with scoping:

- `feat(scope): description` - Core features or Docs content
- `fix(scope): description` - Core patches or Docs corrections

Examples:

```
feat(core-plugins): add abbreviations plugin
feat(docs-accessmap): add user manual page
fix(core-util): fix nav generator logic
fix(docs-walksheds): fix typo
```

#### Branch Naming

Follow GitHub flow with structured branch names:

**Format**: `type/scope/<work-item-number>-short-description`

**Examples**:

```
feat/core-plugins/1234-add-abbreviations-plugin
feat/docs-accessmap/1024-add-user-manual-page
fix/core-util/9876-fix-nav-generator-logic
fix/docs-walksheds/2048-fix-typo
```

#### Pull Request & Release Process

1. Create a feature branch following the naming convention
2. Make commits using conventional commit format
3. Open a pull request to `main` and merge it

#### Changelog

[CHANGELOG.md](CHANGELOG.md) is the sole update-tracking record. Record only versioned release updates; do not create or use Git tags or GitHub releases for update tracking.

1. Use the repository's [changelog skill](.agents/skills/update-changelog/SKILL.md) when preparing a versioned release entry from the relevant unrecorded commits.

2. Review the generated entry, including any commits omitted under the skill's inclusion rules or that appear miscategorized.

3. Commit the versioned changelog update.

### Getting Started (Windows 10/11)

This section of the guide explains how to set up a Windows environment for contributing to the TCAT Wiki for the first time.

#### Legend

1. Keyboard shortcut to press | Action

    (`Shift`+`C`) | Copy

2. Command to enter into terminal

    [`someCommand --arguments \<path>`]

#### Installation and Setup

1. Install [Visual Studio Code](https://code.visualstudio.com/)
    1. Install VS Code Extensions
        1. [EditorConfig for VS Code](https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig)

        2. [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)

        3. [Markdown All in One](https://marketplace.visualstudio.com/items?itemName=yzhang.markdown-all-in-one)

        4. [YAML](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml)

        5. [Even Better TOML](https://marketplace.visualstudio.com/items?itemName=tamasfe.even-better-toml)

        6. [Zensical Studio](https://marketplace.visualstudio.com/items?itemName=zensical.zensical-studio)

2. Clone the repository

    ```powershell
    git clone https://github.com/TaskarCenterAtUW/tcat-wiki
    cd tcat-wiki
    ```

3. Install [uv](https://docs.astral.sh/uv/getting-started/installation/), which manages Python and the virtual environment

4. Install the locked Python environment (uv downloads Python if needed)

    ```powershell
    uv sync
    ```

5. Run commands in that environment with `uv run`. You don't need to activate it.

#### Dependencies

`pyproject.toml` lists the dependencies, and `uv.lock` records the exact versions. Commit both files together.

- Add or remove a dependency: `uv add <package>` or `uv remove <package>`. For tools that the site build doesn't need, add `--group test` for the tests or `--dev` for anything else.
- Update the locked versions: `uv lock --upgrade`, then `uv sync`. Zensical stays at its pinned version. `uv upgrade` is different: it also raises the versions in `pyproject.toml`, including the Zensical pin.
- Move to a new Zensical version: `uv add zensical==<version>`.

### Editing Instructions

Refer to the documentation for [Zensical](https://zensical.org/docs/).

#### Guide Files

By default, guides appear in both their parent page's guides section and in the main guides list. You can control this using frontmatter flags (YAML comments, invisible on the built page).

To exclude a guide from its parent's guides section:

```yaml
---
title: Your Guide Title
tags:
    - Guide
# exclude-from-parent-guides-list
---
```

To exclude a guide from the main guides list:

```yaml
---
title: Your Guide Title
tags:
    - Guide
# exclude-from-main-guides-list
---
```

Both flags can be used together to exclude a guide from all guides lists.

#### Content Style Guide

Use the golden samples in [templates/content/README.md](templates/content/README.md) rather than live docs pages when checking content structure and formatting.

The full editor-facing guide lives in [.agents/instructions/content-style.instructions.md](.agents/instructions/content-style.instructions.md). Apply these conventions when writing or revising content in `docs/`:

- Choose the closest golden sample before drafting or reviewing:
    - [templates/content/topic-index.md](templates/content/topic-index.md) for topic landing pages
    - [templates/content/tutorial.md](templates/content/tutorial.md) for single-page tutorials
    - [templates/content/user-manual-index.md](templates/content/user-manual-index.md) for user manual landing pages
    - [templates/content/subpage.md](templates/content/subpage.md) for tutorial and user manual subpages
- For multi-page tutorial indexes, combine the opening pattern from [templates/content/tutorial.md](templates/content/tutorial.md) with the table-of-contents pattern from [templates/content/user-manual-index.md](templates/content/user-manual-index.md).
- Open each guide with frontmatter, a `##` page heading that matches the frontmatter title, a one-sentence opener, the standard Guides List reference, and a horizontal rule.
- Use the required first sentence for the page type:
    - Tutorials and tutorial index pages begin with `This tutorial...`
    - User manual index pages begin with `This user manual...`
    - Tutorial and user manual subpages begin with `This section...`
- Write for one clear user goal per page. Break procedures into `###` sections and ordered lists, using either named steps or numbered subsections depending on the complexity of the workflow.
- Use short, imperative steps. Bold exact UI labels and use code formatting for commands, filenames, IDs, placeholders, headers, and literal values.
- When readers must substitute values, explain the placeholders once and provide a concrete example when it materially improves clarity.
- Add screenshots only when they clarify a step or confirm a state. Place them directly after the relevant step and write alt text that identifies both the screen and the key focus area.
- Use admonitions sparingly for cautions, waiting states, tips, and success confirmations.
- Prefer plain language, active voice, and verified instructions over exhaustive explanation. Do not invent undocumented behavior or UI details.

#### Images

Where possible, follow these guidelines for images:

1. Format: `.avif` for screenshots and `.png` for other images

2. Responsive floated images: Add `.img-right` to float an image at one-third of its content column, or set its width as a percentage of that column:

    ```markdown
    ![alt text](image.png){ .img-right style="--img-width: 50%;" }
    ```

    Use `.img-right-sm` or `.img-right-lg` for the 25% or 50% default. The `--img-width` value overrides the class default; the image keeps its aspect ratio. For non-floated screenshots, use `.img-contained` with the same `--img-width` setting to center an image at a percentage of its content column.

3. Fixed-width images: Use `{ width="300" }` for a width in CSS pixels:

    ```markdown
    ![alt text](image.png){ width="300" }
    ```

Refer to [Zensical: Images](https://zensical.org/docs/authoring/images/) for more information.

##### Screenshots

For creating screenshots with a consistent style, Firefox DevTools is to be used.

1. Open Firefox DevTools

    (`F12`)

2. Open Responsive Design View

    (`Ctrl`+`Shift`+`M`)

3. Add custom device profiles:
    1. Name: `[Screenshot] Web - Portrait`
        1. Size: `810`x`1440`

        2. Device Pixel Ratio: `1`

        3. User Agent String: `Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:140.0) Gecko/20100101 Firefox/140.0`

    2. Name: `[Screenshot] Web - Landscape`
        1. Size: `1440`x`900`

        2. Device Pixel Ratio: `1`

        3. User Agent String: `Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:140.0) Gecko/20100101 Firefox/140.0`

4. It is recommended to remove all embedded metadata, such as with the use of [ExifToolGUI](https://exiftool.org/gui/).

5. Capture the source screenshot(s):
    - When the target site has an app-level light/dark control, capture matching screenshots in both app themes and name the sources `image.light.png` and `image.dark.png`.
    - If the target has no app-level theme control, capture one source as `image.png`; do not simulate a theme with browser or operating-system settings.

6. Process screenshots with the `process_screenshot.py` utility to generate Wiki light/dark variants with borders and drop shadows:

    ```powershell
    # Process a single screenshot
    uv run python .\utilities\process_screenshot.py docs\resources\images\example\screenshot.png

    # Process matching app light/dark screenshots
    uv run python .\utilities\process_screenshot.py docs\resources\images\example\screenshot.light.png docs\resources\images\example\screenshot.dark.png

    # Process all images in a directory
    uv run python .\utilities\process_screenshot.py docs\resources\images\example\

    # Process recursively with a custom profile
    uv run python .\utilities\process_screenshot.py docs\resources\images\ --recurse --profile uw-purple

    # Regenerate existing output files
    uv run python .\utilities\process_screenshot.py screenshot.png --overwrite
    ```

    The script converts non-AVIF sources to lossless `.avif` files and produces two near-lossless variants at quality `90`, using the slowest AVIF compression setting:
    - `{name}.avif` — lossless source image
    - `{name}-light.avif` — dark border + drop shadow for light theme pages
    - `{name}-dark.avif` — light border + glow for dark theme pages

    A generic source produces both Wiki variants from the same page appearance. A `.light.png`/`.dark.png` pair produces only its matching variant.

    Reference them in Markdown with Zensical's theme-switching fragments:

    ```markdown
    ![Alt text](path/to/image-light.avif#only-light)
    ![Alt text](path/to/image-dark.avif#only-dark)
    ```

    Mode-tagged source files (e.g., `image.light.png`, `image.dark.png`) generate only the matching variant. Run with `--help` for all options including per-variant color/shadow overrides.

##### Image Annotations

For creating image annotations with a consistent style, follow these guidelines.

1. Highlight box
    1. Use: Indicating an area of focus in an image.
    2. Style: Use the native keyboard navigation highlight
    3. Example:
        ```md
        ![Screenshot of TDEI Portal Dashboard page with the Copy API Key button highlighted.](docs/resources/images/workspaces/tutorial/workspace-export/dashboard-h-api-key-copy-light.png#only-light)
        ![Screenshot of TDEI Portal Dashboard page with the Copy API Key button highlighted.](docs/resources/images/workspaces/tutorial/workspace-export/dashboard-h-api-key-copy-dark.png#only-dark)
        ```
        ![Screenshot of TDEI Portal Dashboard page with the Copy API Key button highlighted.](docs/resources/images/workspaces/tutorial/workspace-export/dashboard-h-api-key-copy-light.png#only-light)
        ![Screenshot of TDEI Portal Dashboard page with the Copy API Key button highlighted.](docs/resources/images/workspaces/tutorial/workspace-export/dashboard-h-api-key-copy-dark.png#only-dark)
    4. Naming convention: For images with highlights, append `-h-$highlightedFeature` before the light/dark identifier.
        1. Example: `dashboard-dark.png` → `dashboard-h-api-key-copy-dark.png`

##### QR Codes

1. Create QR codes using [Project Nayuki's QR Code generator library](https://github.com/nayuki/QR-Code-generator).

#### Assistant Knowledge Base (AKB)

The AKB transcript ingestion pipeline extracts domain knowledge from meeting transcripts and proposes changes to `docs/assistant/`.

1. Download the Zoom transcript (`.txt` VTT format) and save it under `local-storage/transcripts/`.

2. Use the repository's [AKB transcript-ingestion skill](.agents/skills/akb-ingest-transcript/SKILL.md) with `local-storage/transcripts/<filename>.txt`. The agent compresses the transcript (stripping timestamps and VTT headers), reads `docs/assistant/dispatch.md` and `docs/assistant/schema.md`, then outputs a bucketed proposal of **New articles** and **Updates**.

3. Review the proposal in chat. Request any changes — the agent will iterate until you reach agreement.

4. Approve the plan. The agent creates or edits files in `docs/assistant/` accordingly.

5. Review all proposed file edits using VS Code's standard agentic edit review flow before accepting.

The script `utilities/akb_compress_transcript.py` can also be run independently to produce a clean `.compressed.txt` file alongside any transcript:

```powershell
uv run python .\utilities\akb_compress_transcript.py local-storage\transcripts\<filename>.txt
```

#### Deployment Checklist

Before opening a pull request (or merging to `main`), run through this checklist to confirm the site is ready to deploy:

1. Install the locked environment

    ```powershell
    uv sync
    ```

2. Run all utility tests and regenerate guides lists, navigation, and link checks

    ```powershell
    cd utilities
    .\run-utils.ps1
    ```

3. Preview the deploy-parity build locally and spot-check changed pages

    ```powershell
    cd ..
    .\utilities\serve.ps1
    ```

4. Commit any generated changes (e.g., updated `guides-list/` indices or `zensical.toml` nav) alongside your content changes

5. Push the branch and open a pull request to `main`. The **Python tests** check runs the utility tests on every push

### Markdown Guide

#### Headers

```
# H1 Header
## H2 Header
### H3 Header
#### H4 Header
##### H5 Header
###### H6 Header
```

#### Text formatting

```
**bold text**
*italic text*
***bold and italic***
~~strikethrough~~
`inline code`
```

#### Links and images

```
[Link text](https://example.com)
[Link with title](https://example.com "Hover title")
![Alt text](image.jpg)
![Image with title](image.jpg "Image title")
```

#### Lists

```
Unordered:
- Item 1
- Item 2
  - Nested item

Ordered:
1. First item
2. Second item
3. Third item
```

#### Blockquotes

```
> This is a blockquote
> Multiple lines
>> Nested quote
```

#### Code blocks

````
```javascript
function hello() {
  console.log("Hello, world!");
}
```
````

#### Tables

```
| Header 1 (Left Aligned) | Header 2 (Center Aligned) | Header 3 (Right Aligned) |
| :---------------------- | :-----------------------: | -----------------------: |
| General Text            |           Label           |                   Number |
| Row 2                   |          Content          |                     Data |
| Row 3                   |          Content          |                     Data |
```

#### Horizontal rule

```
---
```

#### Task lists

```
- [x] Completed task
- [ ] Incomplete task
- [ ] Another task
```

#### Escaping characters

```
Use backslash to escape: \* \_ \# \`
```

#### Line breaks

```
End a line with two spaces
to create a line break.

Or use a blank line for a new paragraph.
```
