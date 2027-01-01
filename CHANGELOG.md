<!-- @format -->

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/) and [Conventional Commits](https://www.conventionalcommits.org/).

## v17.12.0 (2026-12-31)

### Added

- **Wiki**: Embedded the published Mapping Momentum contribution reports on event pages, and the report library on the events index
- **Wiki**: Added event pages for 15 events with published Mapping Momentum reports

### Changed

- **Wiki**: Renamed OpenSidewalks Mappy Hours to TCAT Office Hours on the events pages

## v17.11.2 (2026-12-31)

### Changes

- **Wiki**: Expanded abbreviations list

## v17.11.1 (2026-12-30)

### Changes

- **Wiki**: Expanded abbreviations list

## v17.11.0 (2026-12-30)

### Added

- **Wiki**: Added the OpenSidewalks Schema 0.4 entities, roadside fields, `cross_slope` field, and surface values to the OpenSidewalks Schema page
    - Details: _New entities are Cycleway, Track, Bicycle Parking, Street Cabinet, Public Transport Platform, and Public Transport Shelter_

### Changed

- **Wiki**: Documented which OpenSidewalks Schema versions the Python validator and the TDEI Portal's OSW - Validate job support
- **Wiki**: Updated the Core Edges in OSW and Custom Points in OSW guides to OpenSidewalks Schema 0.4
- **Wiki**: Updated knowledge base articles on OpenSidewalks entities, versions, validation, and licensing for OpenSidewalks Schema 0.4

### Fixed

- **Wiki**: Added the required `_u_id` and `_v_id` fields to the Core Edges in OSW guide's examples
- **Wiki**: Corrected the heading hierarchy on the OpenSidewalks Schema page, so that Custom Entities and Fields are no longer listed under Adjacent Entities
- **Wiki**: Corrected the `incline` example in the Core Edges in OSW guide from a percentage string to a number
- **Wiki**: Removed `opening_hours` from the Wood entity's optional fields, because the schema doesn't allow it

## v17.10.0 (2026-12-28)

### Added

- **Wiki**: Added the Mapping Momentum User Manual

## v17.9.7 (2026-12-28)

### Added

- **Core**: Added a workflow that runs the utility tests on every push to a pull request

### Changed

- **Core**: Switched Python environment and package management to uv
    - Details: _`pyproject.toml` and `uv.lock` replace `requirements.txt`. The deploy workflow, Dependabot, and setup instructions now use uv, on Python 3.15_

## v17.9.6 (2026-12-28)

### Fixed

- **Utilities**: Fixed the guides list path test failing on Linux

## v17.9.5 (2026-12-24)

### Changed

- **Core**: Upgraded Zensical to 0.1.8

## v17.9.4 (2026-12-24)

### Changed

- **Wiki**: Added custom icons to the Element Type Icon Guide

### Fixed

- **Wiki**: Updated outdated Workspaces creation steps in the Create a Workspace guide and the Import OSM Data tutorial
- **Wiki**: Stopped expanding "AVIV" in the AVIV ScoutRoute name in knowledge base articles
- **Wiki**: Corrected knowledge base articles on OS-CONNECT downloads, AVIV ScoutRoute app access, batch walksheds, quest icons, and QA/QC imagery dates
- **Wiki**: Fixed references to renamed or missing articles across the knowledge base
- **Wiki**: Corrected the App Access values in the Workspaces Dashboard guide
- **Wiki**: Added the Merge action and corrected role permissions, disabled actions, and N/A values in the Workspaces Dashboard guide
- **Wiki**: Fixed a broken link on the OpenSidewalks page

## v17.9.3 (2026-12-24)

### Fixed

- **Wiki**: Added the OpenSidewalks definition of each OS-CONNECT feature type to the knowledge base
- **Wiki**: Spelled out abbreviations at first use across knowledge base articles, using the wiki's abbreviations list
- **Wiki**: Added the roles needed to create a workspace to the knowledge base
- **Wiki**: Moved State of the Map US 2026 from Upcoming Events to Past Events
- **Wiki**: Fixed broken and outdated links on project pages
- **Wiki**: Explained the `WSP` (Washington State Proviso) prefix and area suffixes in OS-CONNECT dataset names
- **Wiki**: Linked the TDEI Performance Dashboard from the TDEI knowledge base article
- **Wiki**: Added CORS, PBF, RBAC, RFC, SDK, and VPN to the abbreviations list and glossary, and spelled them out at first use in the knowledge base
- **Wiki**: Fixed misplaced sections in the crossing and curb ramp attributes knowledge base articles
- **Wiki**: Added common chatbot phrasings to knowledge base articles on workspace review

## v17.9.2 (2026-12-24)

### Changed

- **Wiki**: Described quality report progress in the TDEI Portal Jobs list
- **Wiki**: Updated abbreviations list
- **Core**: Upgraded Zensical to 0.1.7

## v17.9.1 (2026-12-24)

### Changed

- **Wiki**: Updated Quest Definition Creator screenshots

## v17.9.0 (2026-12-14)

### Added

- **Wiki**: Added TDEI Performance Dashboard page
    - Details: _Explains each section and card on metrics.tdei.us, and links the page from the TDEI overview_

## v17.8.3 (2026-12-11)

### Changed

- **Wiki**: Updated Workspaces guides for Rapid 3 as the default editor, with Rapid 2 as the legacy option
    - Details: _Covers the Dashboard, Contribute to a Project, Validate for a Project, Review, and Workspaces overview pages_

## v17.8.2 (2026-12-11)

### Fixed

- **Wiki**: Updated outdated Workspaces knowledge base articles on editors, imagery, and export
    - Details: _Rapid 3 is now the default editor for OSW workspaces with Rapid 2 as legacy, Project imagery sets the Rapid background, and Download produces a `.zip` rather than an `.osm` file_
- **Wiki**: Fixed the download button name in the Workspaces export guide

## v17.8.1 (2026-12-10)

### Fixed

- **Core**: Fixed stale paths and options in agent guidance
    - Details: _Corrected the walksheds folder, stylesheet path, and `run-utils.ps1` options in AGENTS.md, and removed the nonexistent `export_rag.py` reference from the assistant schema_
- **Core**: Removed unused `tdei-walkshed` title mapping from navigation generator

## v17.8.0 (2026-12-08)

### Changed

- **Wiki**: Updated assistant knowledge base articles
- **Wiki**: Updated Download OS-CONNECT tutorial
- **Core**: Upgraded Zensical to v0.1.6

## v17.7.0 (2026-12-02)

### Changed

- **Wiki**: Updated assistant knowledge base articles
- **Core**: Upgraded Zensical to v0.1.5
- **Core**: Updated agent guidance about evidence source language

## v17.6.0 (2026-11-30)

### Changed

- **Core**: Upgraded Zensical to v0.1.4

### Fixed

- **Wiki**: Fixed abbreviation list syntax error
- **Core**: Updated tests to catch abbreviation list syntax errors

## v17.5.0 (2026-11-25)

### Added

- **Wiki**: Added OS-CONNECT production process AKB article
- **Wiki**: Added fallback project information contact AKB article
- **Wiki**: Added workflow AKB article for deactivating released datasets without data loss

## v17.4.0 (2026-11-24)

### Changed

- **Wiki**: Updated Workspaces AKB articles
- **Wiki**: Updated QA/QC AKB articles
- **Wiki**: Added OS-CONNECT attribute AKB articles

## v17.4.0 (2026-11-20)

### Changed

- **Wiki**: Updated OpenSidewalks Schema documentation of Custom Entities
- **Core**: Upgraded Zensical to v0.1.3

## v17.3.0 (2026-11-15)

### Changed

- **Wiki**: Updated information about source code availability

## v17.2.0 (2026-11-11)

### Changed

- **Wiki**: Updated abbreviations list

## v17.1.0 (2026-11-10)

### Changed

- **Wiki**: Updated abbreviations list
- **Core**: Upgraded Zensical to v0.1.1

## v17.0.0 (2026-11-05)

### Changed

- **Core**: Upgraded Zensical to v0.1.0

## v16.11.0 (2026-11-04)

### Changed

- **Wiki**: Documented TDEI SSO login for the TDEI Portal and Workspaces
- **Wiki**: Updated abbreviations list

## v16.10.0 (2026-11-02)

### Changed

- **Wiki**: Updated abbreviations list
- **AKB**: Updated AKB articles based on Office Hours transcripts and API docs

## v16.9.0 (2026-10-27)

### Changed

- **Core**: Upgraded Zensical to 0.0.73
- **AKB**: Removed `do_not_claim` from AKB schema and articles
- **Wiki**: Updated abbreviations list
- **Core**: Removed unnecessary hidden section in changelog

### Fixed

- **Wiki**: Fixed uncommon characters in Wiki pages
- **Core**: Fixed miscellaneous issues in Python scripts
- **Core**: Cleaned up unused templates\images\screenshots

## v16.8.0 (2026-10-22)

### Added

- **Core**: Added a skill for capturing and assembling labeled collages of built documentation pages
- **Core**: Added control for making floated image widths configurable as percentages of their content column

### Changed

- **Wiki**: Updated AVIV ScoutRoute user manual
- **Wiki**: Updated AVIV ScoutRoute Assistant Knowledge Base articles
- **Wiki**: Updated abbreviations list
- **Core**: Upgraded Zensical to 0.0.71

## v16.7.0 (2026-10-15)

### Changed

- **Core**: Added OS-CONNECT Chatbot (prod) ingest signal automation
- **Wiki**: Clarified AccessMap's rating popup appearance trigger
- **Wiki**: Documented the minimum and maximum values for AccessMap sliders
- **Wiki**: Documented whether AccessMap URLs preserve date and time selections

### Fixed

- **Wiki**: Fixed inconsistent AccessMap region selector location wording
- **Wiki**: Fixed inconsistencies in AccessMap Assistant Knowledge Base articles

## v16.6.0 (2026-10-12)

### Changed

- **Wiki**: Updated documentation related to LFQD Schema v3.2.1 (support recency_period=0) and LFQD Creator v0.12.0 (support LFQD Schema v3.2.1)

## v16.5.0 (2026-10-09)

### Changed

- **Wiki**: Updated Workspaces user manual pages
- **Wiki**: Updated Workspaces Assistant Knowledge Base articles

## v16.4.0 (2026-10-09)

### Changed

- **Wiki**: Updated abbreviations list
- **Wiki**: Updated Workspaces dashboard screenshot

## v16.3.0 (2026-09-29)

### Changed

- **Wiki**: Updated Assistant Knowledge Base articles

## v16.2.0 (2026-09-25)

### Added

- **Wiki**: Added TDEI Data Viewer overview and user manual

## v16.1.0 (2026-09-24)

### Added

- **Wiki**: Added AutoCapture documentation to the LFQD Creator manual

### Changed

- **Wiki**: Updated LFQD Creator User Manual; refreshed screenshots
- **Core**: Updated screenshot-capture guidance and contributor instructions

## v16.0.0 (2026-09-23)

### Added

- **Wiki**: Added Workspaces user manual

### Changed

- **Wiki**: Moved JOSM settings tutorial under Workspaces
- **Wiki**: Removed top-level JOSM section

## v15.19.0 (2026-09-14)

### Changed

- **Core**: Bumped Zensical to 0.0.62

### Fixed

- **Utilities**: Fixed the Windows preview wrapper's Zensical configuration path
- **Core**: Kept GLightbox styles available across instant navigation

## v15.18.0 (2026-09-11)

### Changed

- **Docs**: Updated remaining AKB stub articles to provisional drafts

## v15.17.0 (2026-09-04)

### Added

- **Core**: Added an AKB screenshot-capturing skill
- **Docs**: Added docs\assistant\livability\concept\amenity-categories.md
- **Docs**: Added docs\assistant\livability\concept\livability-analysis.md
- **Docs**: Added docs\assistant\livability\concept\mobility-profiles.md
- **Docs**: Added docs\assistant\livability\workflow\analyze-location.md
- **Docs**: Added docs\assistant\livability\workflow\configure-profile.md
- **Docs**: Added docs\assistant\livability\workflow\filter-amenities.md

### Changed

- **Docs**: Updated docs\aviv-scoutroute\quests\creator\user-manual\editor-overview.md
- **Docs**: Updated docs\aviv-scoutroute\user-manual\completing-quests.md
- **Docs**: Updated docs\assistant\aviv-scoutroute\concept\quest-contributions.md
- **Docs**: Updated docs\assistant\aviv-scoutroute\concept\quest-definition-resurvey-interval.md
- **Docs**: Updated docs\assistant\aviv-scoutroute\concept\quest-definition-resurvey-interval.md
- **Docs**: Updated docs\assistant\aviv-scoutroute\concept\quest-visibility-and-local-state.md
- **Docs**: Updated docs\assistant\aviv-scoutroute\workflow\complete-and-submit-a-quest.md
- **Docs**: Updated docs\assistant\workspaces\workflow\review-quest-contributions.md
- **Docs**: Updated docs\assistant\livability\workflow\select-mobility-profile.md
- **Docs**: Updated docs\assistant\os-connect\concept\street-name-vs-is-sidepath-of-name.md
- **Docs**: Updated docs\assistant\os-connect\concept\width-attribute.md
- **Core**: Updated and compacted agent skills

## v15.16.0 (2026-09-02)

### Changed

- **Core**: Bumped Zensical to 0.0.58

## v15.15.0 (2026-09-02)

### Added

- **Docs**: Added durable UIDs to Assistant Knowledge Base articles and updated the schema and article template to support them
- **Core**: Added an AKB new-article skill and updated the AKB workflow skills
- **Utilities**: Added UID generation and retired-UUID tracking support; updated the AKB builders and tests

### Fixed

- **Docs**: Improved table formatting in the Assistant Knowledge Base schema file

## v15.14.0 (2026-08-28)

### Changed

- **Docs**: Updated Assistant Knowledge Base articles

### Fixed

- **Utilities**: Fixed typing in utilities\akb_generate_dispatch.py

## v15.13.0 (2026-08-28)

### Changed

- **Utilities**: Rewrote PowerShell utilities in Python
- **Utilities**: Updated AKB dispatch and glossary builders to not output date-only changes

## v15.12.1 (2026-08-28)

### Changed

- **Utilities**: Renamed scripts to follow Python's `snake_case` module-naming convention
- **Core**: Updated changelog conventions

## v15.12.0 (2026-08-26)

### Added

- **Docs**: Created docs\aviv-scoutroute\quests\creator\
- **Docs**: Updated docs\opensidewalks\tasking-manager\project-list.md
- **Docs**: Updated docs\assistant\aviv-scoutroute\concept\quest-definition-element-targeting.md
- **Docs**: Updated docs\assistant\aviv-scoutroute\concept\quest-definition-query-syntax.md
- **Docs**: Updated docs\aviv-scoutroute\quests\element-query.md
- **Docs**: Updated docs\assistant\aviv-scoutroute\workflow\design-conditional-follow-up-quests.md
- **Docs**: Updated docs\assistant\aviv-scoutroute\concept\quest-answer-dependency-logic.md
- **Docs**: Updated docs\assistant\aviv-scoutroute\concept\quest-dependency-evaluators.md
- **Docs**: Updated docs\accessmap\user-manual\profiles.md
- **Docs**: Updated docs\accessmap\user-manual\navigation.md

## v15.11.1 (2026-08-24)

### Fixed

- **Docs**: Fixed whitespace in frontmatter of docs\walksheds\tutorial\add-extension-dataset.md

## v15.11.0 (2026-08-24)

### Added

- **Core**: Upgraded Zensical to 0.0.57
- **Docs**: Created docs\walksheds\tutorial\add-extension-dataset.md

### Fixed

- **Docs**: Updated utility link on docs\opensidewalks\schema\custom-points-in-osw.md
- **Core**: Standardized changelog verbiage

## v15.10.0 (2026-08-21)

### Added

- **Docs**: Updated docs\assistant\aviv-scoutroute\concept\quest-definition-creator.md
- **Docs**: Updated docs\assistant\aviv-scoutroute\concept\quest-definition-feature-presets.md
- **Docs**: Updated docs\assistant\aviv-scoutroute\concept\quest-definition-custom-icons.md
- **Docs**: Updated docs\assistant\aviv-scoutroute\workflow\upgrade-quest-definition.md
- **Docs**: Updated docs\assistant\aviv-scoutroute\workflow\renumber-quest-definition.md
- **Docs**: Updated docs\assistant\walksheds\concept\walkshed-batch-input.md
- **Docs**: Updated docs\assistant\walksheds\concept\walkshed-map-symbols.md
- **Docs**: Updated docs\assistant\walksheds\workflow\compare-walkshed-profiles.md
- **Docs**: Updated docs\assistant\walksheds\concept\walkshed-batch-output.md
- **Docs**: Updated docs\assistant\aviv-scoutroute\concept\quest-definition-resurvey-interval.md
- **Docs**: Updated docs\assistant\tdei\concept\tdei-data-security.md
- **Docs**: Updated docs\assistant\cross-platform\concept\documentation-audience-baseline.md
- **Docs**: Updated docs\assistant\walksheds\concept\school-accessibility-analysis.md
- **Docs**: Moved and updated docs\assistant\cross-platform\concept\crossing-links.md

## v15.9.0 (2026-08-20)

### Added

- **Docs**: Updated docs\assistant\qa-qc\concept\edge-betweenness.md
- **Docs**: Updated docs\assistant\qa-qc\concept\path-count.md
- **Docs**: Updated docs\assistant\workspaces\concept\qr-code-name-change.md
- **Docs**: Updated docs\assistant\workspaces\workflow\invite-to-workspace-team.md
- **Docs**: Updated docs\assistant\workspaces\workflow\set-up-tasking-manager-project.md
- **Docs**: Updated docs\assistant\accessmap\workflow\plan-and-share-a-route.md
- **Docs**: Updated docs\assistant\accessmap\concept\feature-feedback.md

## v15.8.0 (2026-08-19)

### Added

- **Docs**: Expanded abbreviations list
- **Docs**: Updated docs\assistant\tdei\concept\job-osw-convert.md
- **Docs**: Updated docs\tdei\portal\user-manual\jobs\osw-convert.md

### Fixed

- **Docs**: Updated contact details

## v15.7.0 (2026-08-14)

### Added

- **Docs**: Updated Assistant Knowledge Base articles

## v15.6.0 (2026-08-14)

### Added

- **Docs**: Refreshed OSM-to-Workspaces tutorial
- **Docs**: Updated abbreviations list

## v15.5.0 (2026-08-13)

### Added

- **Core**: Bumped Zensical to 0.0.54

## v15.4.0 (2026-08-10)

### Added

- **Core**: Bumped Zensical to 0.0.53
- **Docs**: Updated Assistant Knowledge Base articles

### Fixed

- **Core**: Reorganized main zensical.toml config to match upstream structure
- **Docs**: Clarify wording around TDEI datasets and Workspaces relationship
    - Details: _Updated docs\assistant\workspaces\workflow\create-a-workspace-from-tdei.md_
    - Details: _Updated docs\tdei\portal\user-manual\datasets.md_
- **Docs**: Updated Assistant Knowledge Base articles

## v15.3.0 (2026-08-10)

### Added

- **Docs**: Refreshed docs\tdei\portal\user-manual\datasets

## v15.2.0 (2026-08-10)

### Added

- **Core**: Sunset event report generation feature

## v15.1.0 (2026-08-05)

### Added

- **Docs**: Refreshed docs\os-connect\data-viewer
- **Docs**: Refreshed docs\tdei\portal\user-manual\jobs
- **Docs**: Updated Assistant Knowledge Base articles
- **Core**: Optimized avif encoding settings

## v15.0.0 (2026-08-03)

### Added

- **Core**: Reduced file size of screenshots by switching to AVIF

## v14.6.0 (2026-08-03)

### Added

- **Docs**: Updated homepage 'User Journeys' section

## v14.5.0 (2026-07-31)

### Added

- **Core**: Bumped Zensical to 0.0.52
- **Docs**: Updated Assistant Knowledge Base articles
- **Docs**: Added authority level count table to dispatch generator
- **Docs**: Updated abbreviations list

### Fixed

- **Docs**: Removed outdated UI description in AccessMap User Manual
- **Docs**: Fixed miscellaneous minor issues in the Assistant Knowledge Base

## v14.4.0 (2026-07-27)

### Added

- **Docs**: Updated Assistant Knowledge Base articles
- **Docs**: Updated os-connect/#dataset-name-suffixes with info about dataset relationships
- **Docs**: Refreshed os-connect/data-viewer/user-manual/feedback

## v14.3.0 (2026-07-24)

### Added

- **Docs**: Updated Assistant Knowledge Base articles

### Fixed

- **Core**: Fixed AKB dispatch generator to use CRLF line endings

## v14.2.0 (2026-07-22)

### Added

- **Core**: Bumped Zensical to 0.0.51
- **Docs**: Ingest TCAT Office Hours transcripts into Assistant Knowledge Base content
- **Docs**: Ingest TCAT Wiki content into Assistant Knowledge Base content

### Fixed

- **Core**: Improved transcript compression utility's filtering of filler speech patterns

## v14.1.0 (2026-07-16)

### Added

- **Docs**: Added assistant guidance for TDEI dataset lineage, source and derivative datasets, external attributes, integration workflows, and Workspaces project group roles

## v14.0.0 (2026-07-16)

### Added

- **Core**: Refreshed project-wide coding instructions with current build, generated-file, documentation, and validation guidance

## v13.4.1 (2026-07-15)

### Fixed

- **Docs**: Fixed formatting error in OpenSidewalks schema table

## v13.4.0 (2026-07-15)

### Added

- **Core**: Added OpenSidewalks logo

## v13.3.0 (2026-07-13)

### Added

- **Core**: Validated that every Assistant Knowledge Base Markdown file has valid YAML frontmatter containing all schema-required keys in the correct order, and included the check in the utility test runner

### Fixed

- **Core**: Updated Assistant Knowledge Base frontmatter enum tests to validate the current `publication_status` and `authority_level` schema fields

- **Core**: Completed missing AKB frontmatter keys and normalized required-key ordering across all assistant articles
- **Core**: Fixed the glossary generator's AKB frontmatter key order
- **Core**: Replaced AKB `review_status` with `publication_status` and migrated publication-aware generators, build filtering, tests, and articles
- **Core**: Replaced the ambiguous `draft` authority level with `provisional`
- **Docs**: Ensured every Assistant Knowledge Base `questions` entry was phrased as an article-relevant question
- **Docs**: Updated product-folder index questions to describe their assistant-facing structure and policies rather than product definitions
- **Core**: Repaired malformed YAML frontmatter in the Safe Routes to School Walksheds workflow article

## v13.2.0 (2026-07-10)

### Added

- **Core**: Added per-status article counts to the generated Assistant Knowledge Base dispatch status legend

## v13.1.0 (2026-07-09)

### Added

- **Core**: Upgrade Zensical to 0.0.50
- **Docs**: Added to the abbreviations list
- **Docs**: Added new `topics` slugs to the AKB schema's themed vocabulary tables
- **Docs**: Added a `Slug` column to the AKB schema's Product tags table (matched each product's `docs/assistant/{topic}/` directory name), renamed the `topics` section to "Topic tags", and added a "Product slugs" table duplicating those slugs as first-class `topics` values, with a short rationale for the intentional duplication
- **Core**: Added `test_akb_content.py` tests, enforcing that (1) the first `products` entry for single-product topic folders matches that folder's owning product, (2) the first `topics` entry matches the parent topic folder's own slug, and (3) every `products` entry has its schema slug present somewhere in `topics`; `cross-platform/` and `support/` are exempt from checks 1-2 as cross-cutting, multi-product sections
- **Docs**: Expanded the AKB schema's product tags table to list all first-class products, and aligned the generated dispatch registry's `products` frontmatter to match
- **Docs**: Restructured the AKB schema's controlled `topics` vocabulary into themed tables covering every product area
- **Docs**: Standardize the "Related Concepts" section across `assistant/index.md`, `assistant/schema.md`, `assistant/intents.md`, and the generated `assistant/dispatch.md` to link to each other with shared, consistent text; update `utilities/akb-generate-dispatch.py` accordingly
- **Core**: Added `test_akb_content.py` tests validating that every AKB article's `products` and `topics` frontmatter values exactly match the controlled vocabularies in `assistant/schema.md`
- **Docs**: Added full frontmatter to AKB schema doc

### Fixed

- **Core**: Documented and tested that agent-layer URLs preserve docs-relative source paths, including `index.md`, while human index pages retain directory URLs
- **Core**: Handled interrupted site preparation and local preview serving without printing a Python traceback
- **Core**: Removed explicit Python Markdown association settings file, no longer needed as of Zensical Studio 0.1.2
- **Docs**: Renamed or case-normalized non-conforming `topics` values in AKB articles to match the schema's updated controlled vocabulary
- **Docs**: Reordered AKB article `products`/`topics` frontmatter so the first `products` entry matches the owning product for the article's parent topic folder, the first `topics` entry matches that folder's slug, and every listed product's slug is present in `topics`, per the new `test_akb_content.py` checks; regenerated `assistant/dispatch.md` afterward
- **Docs**: Fixed a stray `QA/QC Reports` `products` value (should be `QA-QC Reports`) and its missing `qa-qc` `topics` slug in `assistant/cross-platform/concept/abbreviations.md`
- **Docs**: Compacted the dispatch registry's status legend table formatting
- **Docs**: Fixed AKB article `products` frontmatter values that did not match the schema's canonical casing
- **Docs**: Updated AKB article `products` frontmatter values for AKB root docs

## v13.0.0 (2026-07-06)

### Added

- **Core**: Refactored build system to publish two parallel layers: Zensical-built human-facing HTML docs + assistant-optimized Markdown

## v12.5.1 (2026-07-01)

### Fixed

- **Docs**: Updated knowledge base article slugs and fixed broken links

## v12.5.0 (2026-07-01)

### Added

- **Core**: Added AKB transcript ingestion pipeline
    - Details: _Added `utilities/akb-compress-transcript.py` to strip VTT headers, timestamps, and blank lines from WebVTT transcripts, producing a clean `.compressed.txt` file. Added `.github/prompts/akb-ingest-transcript.prompt.md` and `.github/agents/akb-transcript-ingester.agent.md` to power the `/akb-ingest-transcript` command, which compresses a transcript, analyzes it against the AKB `dispatch.md` and `schema.md`, proposes bucketed new-article and update changes in chat, and applies them after user approval._

## v12.4.1 (2026-06-30)

### Fixed

- **Docs**: Fixed broken image comparison sliders

## v12.4.0 (2026-06-30)

### Added

- **Docs**: Added abbreviations and acronyms glossary with automated build process integrated into utility runner script

### Fixed

- **Docs**: Fixed links

## v12.3.0 (2026-06-29)

### Added

- **Docs**: Restructured the assistant knowledge base, updated the schema, and reorganized sections

### Fixed

- **Docs**: Fixed broken links, dash and apostrophe encoding issues, and author-facing link annotations across AKB pages
- **Docs**: Fixed AKB page slugs; aligned instructions with the updated AKB schema; cleaned up stale files and paths

## v12.2.0 (2026-06-24)

### Added

- **Core**: Updated `run-utils` utility to support skipping internal or external links

## v12.1.0 (2026-06-24)

### Fixed

- **Docs**: Improved table formatting

## v12.0.0 (2026-06-23)

### Added

- **Core**: Added assistant knowledge base
- **Core**: Updated build and deployment workflow to publish Assistant Knowledge Base pages as both user-facing Zensical-built HTML and raw Markdown
- **Core**: Upgraded Zensical to 0.0.46

## v11.12.1 (2026-06-02)

### Fixed

- **Core**: Removed extra colon in Dependabot commit message prefix

## v11.12.0 (2026-05-22)

### Added

- **Core**: Configured Dependabot for root Python dependencies and GitHub Actions updates
- **Docs**: Expanded the site-wide abbreviations list

### Fixed

- **Core**: Pin `zensical` to `0.0.43` so framework upgrades remain manual

## v11.11.0 (2026-05-11)

### Added

- **Core**: Improved AI-consumption support with `llms.txt` and `robots.txt` files
- **Docs**: Added minimal NDA event pages and supporting stats

### Fixed

- **Docs**: Repaired links and anchors and escaped non-link bracket text
- **Core**: Prevented an unnecessary trailing comma in generated nav output

## v11.10.1 (2026-04-29)

### Fixed

- **Docs**: Fixed embedded converter iframe on "Import Curb Ramp Data into the TDEI" tutorial

## v11.10.0 (2026-04-29)

### Added

- **Core**: Added AccessMap sprites
    - Details: _Extracted individual sprites from https://www.accessmap.app/sprite.svg and saved each as a separate image._

## v11.9.0 (2026-04-24)

### Added

- **Core**: Added content style guidance system
    - Details: _Added golden sample templates per page type and updated both user-focused and AI-targeted documentation guidance._

## v11.8.1 (2026-04-22)

### Fixed

- **Core**: Fixed `nav_order` keyboard/screen-reader focus order.
    - Details: _The CSS `order` property was already correcting the visual sequence, but DOM order (which screen readers and keyboard tab navigation follow) remained alphabetical. A new `sortNavByOrder` function in `extra.js` reads each item's `style.order` value and reappends DOM nodes in sorted order after every navigation event, aligning reading/focus order with visual order (WCAG SC 1.3.2, SC 2.4.3)._
- **Core**: Updated padding on breadcrumbs and left sidebar sections to prevent clipping of keyboard focus ring

## v11.8.0 (2026-04-21)

### Added

- **Core**: Added insert-image prompt

## v11.7.0 (2026-04-20)

### Added

- **Docs**: Updated image paths; replaced outdated screenshots

### Fixed

- **Docs**: Reorganized TDEI Portal images into `images/tdei/portal/` subdirectory structure

## v11.6.0 (2026-04-17)

### Added

- **Docs**: Refreshed the Workspaces section

## v11.5.1 (2026-04-16)

### Fixed

- **(Core)**: Improved build-and-deploy workflow

## v11.5.0 (2026-04-16)

### Added

- **Core**: Added Google Analytics with cookie consent dialog
- **Core**: Added footer "Change cookie settings" link, relocated after the "Made with Zensical" credit

### Fixed

- **Core**: Fixed vertical alignment of checkbox list item text

## v11.4.1 (2026-04-15)

### Fixed

- **Core**: Fixed top-of-page padding
- **Core**: Cleaned up `extra.css`

## v11.4.0 (2026-04-07)

### Added

- **Docs**: Added WAGISA abbreviation

### Fixed

- **Docs**: Removed misleading "(PDF)" label from the Jurisdiction Snapshot link on the home page
- **Docs**: Removed TDEI architecture chart from the home page

## v11.3.0 (2026-04-03)

### Added

- **Docs**: Added tip in the TDEI Portal Datasets page explaining that the Dataset filter returns all partial matches, not just exact matches, with a visual example

### Fixed

- **Docs**: Improved alt text on TDEI Portal Datasets page images for better accessibility

## v11.2.0 (2026-04-03)

### Added

- **Docs**: Added dataset name suffix reference with table, examples, and visual guide to OS-CONNECT documentation

## v11.1.0 (2026-04-02)

### Added

- **Core**: Added GitHub repo link and view/edit page action buttons; repositioned them into the right sidebar "On this page" header to keep them accessible but visually unobtrusive

## v11.0.0 (2026-03-30)

### Added

- **Core**: Added changelog
