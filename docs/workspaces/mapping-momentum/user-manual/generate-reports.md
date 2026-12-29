---
title: Generate Reports
nav_order: 7
tags:
    - Guide
    - Internal
    - Developer
# exclude-from-main-guides-list
---

<!-- @format -->

## Generate Reports

This section explains how to generate event and aggregate reports on your computer.

_For a list of all guides on the TCAT Wiki, refer to the [Guides List](../../../guides-list/index.md)._{ .guides-list-ref }

---

### Before You Begin

1. [Set up Mapping Momentum](setup.md).
2. [Configure each event](event-configuration.md) and save its quest definition.

!!! danger "Full reports identify contributors"

    Full reports, `stats.json` files, and quest answer logs contain usernames. Keep them on your computer, and share them only with the teams and partners who need them.

---

### Generate One Event

Use this for a new event, or for an event that you will not publish.

1. Check the numbers without saving any files:

    ```powershell
    uv run mapping-momentum event --config configs/events/2027-04-10-example-walk --dry-run
    ```

2. Generate the full report:

    ```powershell
    uv run mapping-momentum event --config configs/events/2027-04-10-example-walk --quest-answer-log
    ```

3. Open `local-output/events/2027-04-10-example-walk/aviv-scoutroute/index.html` in a web browser.

To make the anonymized version, add `--anonymize` and a different output folder, so that it does not replace the full report:

```powershell
uv run mapping-momentum event --config configs/events/2027-04-10-example-walk --quest-answer-log --anonymize --output-dir local-output/anonymized
```

---

### Generate Every Report

Use this to prepare a new version of the report library. It generates every event that is not marked `"publish": false`, and every aggregate report, in both full and anonymized versions.

```powershell
uv run python utilities/generate_all.py
```

The command prints the location of the full and anonymized reports when it finishes. If it stops partway, continue with the events that are left:

```powershell
uv run python utilities/generate_all.py --resume
```

`--resume` reuses every event report that is already complete, even if its config or workspace has changed since. To refresh one of those events, delete its folder under `full/events/` first.

---

### Find the Results

`generate_all.py` saves reports in a folder named for the installed version of Mapping Momentum:

```text
local-output/
└── v1.15.0/
    ├── full/
    │   ├── aggregates/<aggregate-id>/
    │   └── events/<event-id>/<activity-id>/
    └── anonymized/
        ├── aggregates/<aggregate-id>/
        └── events/<event-id>/<activity-id>/
```

Each report's folder contains:

- `index.html`: the report
- `stats.json`: the data behind the report
- `quest-answer-log.csv`: the quest answer log, for events only

#### Quest answer log

The quest answer log is a comma-separated values (CSV) file with one row for each question whose answer changed. It lists who submitted the answer, when, the feature, the question, the previous answer, and the new answer. It includes text and number answers, which the report's totals leave out.

The log starts at the beginning of the event's time window. If a feature already had answers, its first edit in the window lists all of them as new.

---

### Combine Reports Without a Config

To combine reports that are not part of the full run, pass their folders to the `aggregate` command:

```powershell
uv run mapping-momentum aggregate --reports local-output/events/2027-04-10-example-walk/aviv-scoutroute local-output/events/2027-05-08-example-walk/aviv-scoutroute --report-id example-series --title "Example Series Aggregate Contribution Report"
```

The result is saved in `local-output/aggregates/example-series/`. Always combine full reports, because contributors are matched by username. To share the result, add `--anonymize` and a different `--output-dir`.

---

### Update a Report's Design or Text

After changing a report template, or a report title in `event.json`, rebuild the page from its saved data instead of reading the workspace again:

```powershell
uv run mapping-momentum event --config configs/events/2027-04-10-example-walk --render-from-stats local-output/events/2027-04-10-example-walk/aviv-scoutroute/stats.json
```

This does not update numbers, pictures, quotes, or video. For those, generate the report again.

---

### Solve Common Problems

- **`No quest definition cache found`**: The event has no `quest-definition.json`. Run `capture-quests` for the event.
- **`Schema validation failed`**: A setting in `event.json` is missing, misspelled, or not supported by the file's `schema_version`. The message names the setting. Check that the `_comment` line is removed.
- **`references unknown or unpublished event`**: An aggregate config lists an event that does not exist or has `publish` set to `false`. Correct the ID, or remove the event from the aggregate.
- **`anonymized reports cannot be aggregated`**: Pass the folders of the full reports to `aggregate`.
- **`must be set together`**: Only one of the two sign-in variables for the Transportation Data Exchange Initiative (TDEI) is set. Refer to [Setup > Sign In to TDEI](setup.md#sign-in-to-tdei).
- **The report is empty or its numbers are too low**: Check that `time_window` is in Coordinated Universal Time (UTC), that `workspace_id` is correct, and that `editors` allows the editor that was used.
- **The numbers are too high**: Staff edits may be counted. Set `editors` to allow only the editor that participants used, or shorten `time_window`.

Dropped connections and temporary server errors are retried automatically, up to four attempts in total.

---

Previous: [Event Configuration](event-configuration.md)

Next: [Publish Reports](publish-reports.md)
