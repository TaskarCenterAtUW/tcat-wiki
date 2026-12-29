---
title: Command Reference
nav_order: 9
tags:
    - Guide
    - Internal
    - Developer
# exclude-from-main-guides-list
---

<!-- @format -->

## Command Reference

This section lists the Mapping Momentum commands and their options.

_For a list of all guides on the TCAT Wiki, refer to the [Guides List](../../../guides-list/index.md)._{ .guides-list-ref }

---

### Before You Run a Command

After you [install Mapping Momentum](setup.md#install-mapping-momentum), run commands from the repository's root folder. Add `--help` to any command to see its options.

In the tables below, options marked _required_ must be included.

---

### `uv run mapping-momentum capture-quests`

Downloads an event's quest definition to `quest-definition.json` in its folder.

| Option                       | Description                                      |
| :--------------------------- | :----------------------------------------------- |
| `--config PATH` _(required)_ | The event's folder, or its `event.json` file     |

---

### `uv run mapping-momentum event`

Generates a report for each activity in one event. It requires signing in to the Transportation Data Exchange Initiative (TDEI), except with `--render-from-stats`.

| Option                       | Description                                                                                             |
| :--------------------------- | :------------------------------------------------------------------------------------------------------ |
| `--config PATH` _(required)_ | The event's folder, or its `event.json` file                                                            |
| `--output-dir PATH`          | Where to save the report. The default is `local-output/`.                                               |
| `--dry-run`                  | Prints the report's data without saving any files                                                       |
| `--quest-answer-log`         | Also saves `quest-answer-log.csv`. It has no effect with `--dry-run` and cannot be used with `--render-from-stats`. |
| `-a`, `--anonymize`          | Replaces contributors' names with labels                                                                |
| `--redact-note-content`      | Hides the text of notes. Use it with `--anonymize`.                                                     |
| `--render-from-stats PATH`   | Rebuilds the report from an existing `stats.json` without reading the workspace                         |
| `--include-setup-changesets` | Counts imports and merges that filled the workspace, which are normally left out                        |

---

### `uv run mapping-momentum aggregate`

Combines full event reports into one aggregate report.

| Option                                | Description                                                                              |
| :------------------------------------ | :--------------------------------------------------------------------------------------- |
| `--reports PATH [PATH ...]` _(required)_ | The report folders or `stats.json` files to combine                                   |
| `--report-id ID` _(required)_         | A lowercase ID, used as the name of the output folder                                    |
| `--title TEXT`                        | The report's title. The default is `Aggregate Contribution Report`.                       |
| `--output-dir PATH`                   | Where to save the report. The default is `local-output/`.                                |
| `-a`, `--anonymize`                   | Replaces contributors' names with labels                                                 |

---

### `uv run mapping-momentum publish`

Prepares, checks, and approves a public snapshot. Refer to [Publish Reports](publish-reports.md).

| Command           | Options                                                                                                           |
| :---------------- | :---------------------------------------------------------------------------------------------------------------- |
| `publish prepare` | `--anonymized-root PATH`: the anonymized reports to use. The default is `local-output/v<version>/anonymized`.      |
| `publish check`   | `--sha SHA` _(required)_: the snapshot's full Secure Hash Algorithm (SHA) value                                                                 |
| `publish approve` | `--sha SHA` _(required)_: the snapshot's full SHA                                                                 |

---

### `uv run mapping-momentum capture`

Saves a workspace's raw data for automated tests, in `tests/golden/fixtures/<name>/`. It replaces an existing folder with the same name. This command is for developers and is not needed to make reports.

| Option                             | Description                                                                       |
| :--------------------------------- | :-------------------------------------------------------------------------------- |
| `--config PATH` _(required)_       | The event's folder, or its `event.json` file                                      |
| `--activity-id ID` _(required)_    | The activity to save                                                              |
| `--fixture-name NAME` _(required)_ | A lowercase name for the saved data                                               |
| `--include-setup-changesets`       | Includes imports and merges that filled the workspace                             |

The saved data contains usernames, and Git does not ignore the folder. Do not commit data from a real event.

---

### `uv run python utilities/generate_all.py`

Generates full and anonymized versions of every published event and aggregate report. It requires a TDEI sign-in.

| Option                       | Description                                                                                                      |
| :--------------------------- | :--------------------------------------------------------------------------------------------------------------- |
| `--resume`                   | Reuses event reports that are already complete                                                                   |
| `--include-setup-changesets` | Counts imports and merges that filled the workspace. It does not change reports that `--resume` reuses.           |

---

Previous: [Publish Reports](publish-reports.md)
