---
title: Publish Reports
nav_order: 8
tags:
    - Guide
    - Internal
    - Developer
# exclude-from-main-guides-list
---

<!-- @format -->

## Publish Reports

This section explains how to check anonymized reports and publish them to the Mapping Momentum report library.

_For a list of all guides on the TCAT Wiki, refer to the [Guides List](../../../guides-list/index.md)._{ .guides-list-ref }

---

### How Publishing Works

Publishing replaces the whole report library with a new snapshot. A snapshot contains every published event, every aggregate report, and a sample report with made-up data. It moves through three stages:

1. **Prepared**: The snapshot is saved on your computer only.
2. **Beta**: The snapshot is pushed to the repository's public `beta` branch, but does not appear in the report library.
3. **Stable**: The snapshot is live in the report library.

Each snapshot is identified by a Secure Hash Algorithm (SHA) value, the long code that Git gives to a commit. Use the same SHA in every step, so that the snapshot you reviewed is the one that is published.

---

### Step 1: Prepare the Snapshot

1. [Generate every report](generate-reports.md#generate-every-report).
2. Prepare the snapshot:

    ```powershell
    uv run mapping-momentum publish prepare
    ```

3. Copy the SHA from the first line of the output and save it for the next steps:

    ```powershell
    $BetaSha = "PASTE_FULL_BETA_SHA_HERE"
    ```

---

### Step 2: Check the Snapshot

```powershell
uv run mapping-momentum publish check --sha $BetaSha
```

The check opens every report in a browser. It confirms that the numbers match the data, looks for accessibility problems, tests the keyboard controls and **Export**, and takes a screenshot. The results are saved in `local-output/v<version>/report-checks/<sha>/`:

- `collage.png`: all of the screenshots in one image
- `screenshots/`: a full-page screenshot of each report
- `result.json`: the outcome of the check

If the check fails, fix the problem that the message describes, then start again from Step 1. The new snapshot has a new SHA.

---

### Step 3: Review for Privacy

Anonymizing replaces the usernames and quoted people's names that Mapping Momentum knows about, including where they appear in notes and quotes. It cannot recognize other personal details. Before you approve a snapshot, look for:

- Names, phone numbers, email addresses, or other personal details in notes
- People, license plates, or homes in contributor photos
- Pictures, captions, quotes, and videos that are not approved for public use
- Workspaces whose data is not meant to be public

To hide the text of an event's notes, set `redact_note_content` to `true` in its [event config](event-configuration.md#event-settings). To leave an event out, set `publish` to `false` and remove it from any aggregate configs. Then generate the reports and prepare the snapshot again.

---

### Step 4: Approve the Snapshot

!!! danger "This step is public"

    Approving pushes the snapshot to a public branch immediately. Anyone can read it there, even before it appears in the report library.

1. Start the approval:

    ```powershell
    uv run mapping-momentum publish approve --sha $BetaSha
    ```

2. If the review is complete, type this sentence exactly:

    ```text
    Yes, I checked these and confirmed there is nothing that needs redaction or anonymization.
    ```

Any other answer cancels the approval, and nothing is pushed.

---

### Step 5: Publish to the Report Library

1. Confirm that the GitHub CLI is signed in:

    ```powershell
    gh auth status
    ```

2. Start the publishing workflow with the same SHA:

    ```powershell
    gh workflow run promote-pages.yml --ref main --field beta_sha="$BetaSha"
    ```

3. Open the repository's [Actions page](https://github.com/TaskarCenterAtUW/mapping-momentum/actions) and wait for **Promote reviewed Pages snapshot** to finish. The workflow confirms that the new snapshot is live.
4. Open the [report library](https://taskarcenteratuw.github.io/mapping-momentum/) and check the new reports.

---

### Link to a Report

Report addresses stay the same each time the library is published, as long as the event and activity IDs do not change:

| Report                             | Address                                                                                  |
| :--------------------------------- | :--------------------------------------------------------------------------------------- |
| Event with one activity            | `https://taskarcenteratuw.github.io/mapping-momentum/events/<event-id>/`                 |
| Event with more than one activity  | `https://taskarcenteratuw.github.io/mapping-momentum/events/<event-id>/<activity-id>/`   |
| Aggregate report                   | `https://taskarcenteratuw.github.io/mapping-momentum/aggregates/<aggregate-id>/`         |

Adding a second activity to an event that is already published changes the address of its first report.

---

### Return to an Earlier Snapshot

To replace the live library with an earlier approved snapshot, run the workflow with that snapshot's SHA and allow the rollback:

```powershell
gh workflow run promote-pages.yml --ref main --field beta_sha="PASTE_EARLIER_BETA_SHA_HERE" --field rollback=true
```

!!! warning "A rollback does not erase data"

    The newer reports stay in the history of the public `beta` and `stable` branches. If a published report contains personal information, tell the Taskar Center for Accessible Technology (TCAT) team right away instead of relying on a rollback.

---

Previous: [Generate Reports](generate-reports.md)

Next: [Command Reference](command-reference.md)
