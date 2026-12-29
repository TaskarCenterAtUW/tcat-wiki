---
title: Event Configuration
nav_order: 6
tags:
    - Guide
    - Internal
    - Developer
# exclude-from-main-guides-list
---

<!-- @format -->

## Event Configuration

This section explains how to describe an event, save its quest definition, and combine events into an aggregate report.

_For a list of all guides on the TCAT Wiki, refer to the [Guides List](../../../guides-list/index.md)._{ .guides-list-ref }

---

### How Configuration Works

Each event has its own folder in `configs/events/`, named with the event's date, organization, and name. The folder holds:

- `event.json`: the event's name, date, workspace, and time window
- `quest-definition.json`: a saved copy of the questions that contributors answered
- Any pictures to show in the report

!!! warning "The repository is public"

    Anyone can read a config that you commit, even when `publish` is `false`. Keep the config of a private event in `local-storage/`, which Git ignores, and pass its path to the commands.

---

### Step 1: Create the Event Config

1. Copy the `configs/events/template` folder and give the copy the event's ID, such as `2027-04-10-example-walk`. Use only lowercase letters, numbers, and hyphens.
2. Open `event.json` in the new folder.
3. Remove the `_comment` line. The config is rejected while it is there.
4. Replace each placeholder with the event's details. Refer to [Event Settings](#event-settings).
5. Save the file.

**Example:**

```json
{
    "schema_version": "1.3",
    "type": "event",
    "redact_note_content": false,
    "id": "2027-04-10-example-walk",
    "name": "Example Community Walk",
    "date": "2027-04-10",
    "publish": true,
    "report": {
        "title": "Example Community Walk — Contribution Report"
    },
    "activities": [
        {
            "id": "aviv-scoutroute",
            "type": "workspace",
            "label": "Example Community Walk",
            "project_group_id": "00000000-0000-0000-0000-000000000000",
            "workspace_id": 123,
            "environment": "prod",
            "editors": { "allow": ["AVIV ScoutRoute"] },
            "quest_definition_url": "https://raw.githubusercontent.com/TaskarCenterAtUW/asr-quests/refs/heads/main/quests/prod/Example/Example.json",
            "time_window": {
                "start": "2027-04-10T17:00:00Z",
                "end": "2027-04-10T20:00:00Z"
            }
        }
    ]
}
```

This event ran from 10:00 AM to 1:00 PM Pacific Daylight Time, which is 17:00 to 20:00 in Coordinated Universal Time (UTC).

---

### Step 2: Save the Quest Definition

Reports use the quest definition to turn stored values into readable questions and answers. Save a copy before you generate the report:

```powershell
uv run mapping-momentum capture-quests --config configs/events/2027-04-10-example-walk
```

The command downloads the file at `quest_definition_url` to `quest-definition.json` in the event's folder, then adds the download time to `event.json` as `quest_definition_retrieval_date`. Run it again if the quest definition changes.

If the workspace's quest definition is not available at a web address, save it in the event's folder as `quest-definition.json` yourself. The file must be a JSON object with an `elements` list. The `quest_definition_url` setting is still required, but reports are generated from the saved file only.

---

### Event Settings

These settings describe the event. All are required unless marked optional.

| Setting                            | What to enter                                                                                                                              |
| :--------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------- |
| `schema_version`                   | `1.3`. Versions `1.1` and `1.2` still work but do not support every setting.                                                                |
| `type`                             | `event`                                                                                                                                    |
| `id`                               | The event's ID, which becomes part of the published report's address. Use the same ID as the folder's name.                                |
| `name`                             | The event's name, as shown in the report library                                                                                           |
| `date`                             | The event's date, as `YYYY-MM-DD`                                                                                                          |
| `activities`                       | One or more workspaces to report on. Each gets its own report. Refer to [Activity Settings](#activity-settings).                           |
| `publish` _(optional)_             | `false` keeps the event out of the full report run, aggregates, and the report library. The default is `true`.                              |
| `redact_note_content` _(optional)_ | `true` replaces the text of every note with `(Note content hidden.)` in anonymized reports. The default is `false`. Requires schema `1.2` or later. |
| `report` _(optional)_              | A `title` and `subtitle` for the report. The defaults are the event's name, and its date and activity label.                                |

---

### Activity Settings

An activity is one workspace and one time window. All settings are required unless marked optional.

| Setting                | What to enter                                                                                                                                        |
| :--------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                   | A short ID that is unique in the event, such as `aviv-scoutroute`                                                                                     |
| `type`                 | `workspace`                                                                                                                                          |
| `label` _(optional)_   | The activity's name, as shown in the report. The default is the activity's `id`.                                                                     |
| `project_group_id`     | The **TDEI Project Group ID** from the [Workspaces Dashboard](../../user-manual/dashboard.md#review-workspace-information). It is kept for reference and does not give access. |
| `workspace_id`         | The **Workspace ID** from the Workspaces Dashboard, as a number without quotation marks                                                              |
| `environment`          | `prod`, `stage`, or `dev`                                                                                                                            |
| `time_window`          | The `start` and `end` of the event in UTC, ending in `Z`. An edit made exactly at `end` is not counted.                                              |
| `quest_definition_url` | The `https://` address of the raw quest definition file                                                                                              |
| `editors` _(optional)_ | Which editors' edits to count. Refer to [Choose Which Editors Count](#choose-which-editors-count). Requires schema `1.3`.                             |

All of an event's activities must use the same quest definition. If they use different ones, create a separate event config for each.

---

### Choose Which Editors Count

Without an `editors` setting, edits from every editor count. To limit them, add either `allow` or `disallow` to the activity, but not both.

Count only edits made in AVIV ScoutRoute:

```json
"editors": { "allow": ["AVIV ScoutRoute"] }
```

Count every edit except those made in JOSM:

```json
"editors": { "disallow": ["JOSM"] }
```

- Leave out version numbers and do not worry about capital letters. `Rapid` covers every version of Rapid.
- `AVIV ScoutRoute` covers its Android and iOS apps, including edits recorded under its other names, `GoInfoGame` and `GIG`.
- Notes always count, because a note does not record which editor made it.

The template allows `AVIV ScoutRoute`, `Rapid`, and `JOSM`. For an event that used only AVIV ScoutRoute, remove the other two so that staff edits are not counted.

---

### Add Pictures, Quotes, and Video

These optional settings add content from the event to its reports. Put `showcase_photos` at the top level of `event.json`. Put the others at the top level or inside `report`.

| Setting           | What to enter                                                                                                     |
| :---------------- | :---------------------------------------------------------------------------------------------------------------- |
| `showcase_photos` | A list of photos for the strip at the top of the report. Each has a `src` and an optional `caption`.              |
| `pictures`        | A folder of images, or a list of image files. Items in a list can have a `src` and a `caption`.                   |
| `quotes`          | A list of quotes. Each has a `quote`, and optionally a `first_name`, `last_name`, `title`, and `organization`.    |
| `slideshow_url`   | The web address of a slideshow, or a list of image addresses                                                      |
| `video_url`       | The web address of a YouTube or Vimeo video, or of a video file                                                   |

**Example:**

```json
"showcase_photos": [
    {
        "src": "photos/group.jpg",
        "caption": "Volunteers mapping a crossing"
    }
],
"quotes": [
    {
        "quote": "I had never noticed how few curb ramps we have.",
        "first_name": "Alex",
        "last_name": "Example",
        "title": "Volunteer"
    }
]
```

Image files must be inside the event's folder, and their paths are relative to it. Supported formats are `.avif`, `.gif`, `.jpg`, `.jpeg`, `.png`, `.svg`, and `.webp`. Write a caption for each picture, because screen readers read it as the picture's description.

!!! warning "Anonymizing does not cover pictures"

    Pictures, captions, slideshows, and videos appear unchanged in anonymized reports. Add only content that is approved for public use.

---

### Combine Events in an Aggregate Report

Each aggregate report has a config file in `configs/aggregates/`. To create one:

1. Create a file named with the report's ID, such as `configs/aggregates/example-series.json`.
2. List the reports to include, using the `id` of each event and activity:

    ```json
    {
        "id": "example-series",
        "title": "Example Series Aggregate Contribution Report",
        "reports": [
            {
                "event_id": "2027-04-10-example-walk",
                "activity_id": "aviv-scoutroute"
            },
            {
                "event_id": "2027-05-08-example-walk",
                "activity_id": "aviv-scoutroute"
            }
        ]
    }
    ```

3. Check that the `id` matches the file name without `.json`, and that no listed event has `publish` set to `false`.

A new event is never added to an aggregate automatically. Add it to every aggregate it belongs to, such as the one for its year.

---

Previous: [Setup](setup.md)

Next: [Generate Reports](generate-reports.md)
