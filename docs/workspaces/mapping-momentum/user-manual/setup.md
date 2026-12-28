---
title: Setup
nav_order: 5
tags:
    - Guide
    - Internal
    - Developer
# exclude-from-main-guides-list
---

<!-- @format -->

## Setup

This section explains how to install Mapping Momentum on a Windows computer and sign in to the Transportation Data Exchange Initiative (TDEI).

_For a list of all guides on the TCAT Wiki, refer to the [Guides List](../../../guides-list/index.md)._{ .guides-list-ref }

---

### Requirements

- [Git](https://git-scm.com/)
- [Python](https://www.python.org/downloads/) 3.14 or later
- [uv](https://docs.astral.sh/uv/getting-started/installation/), which installs the project's dependencies
- A TDEI account that belongs to the project group of each workspace you report on
- To publish reports: write access to the [Mapping Momentum repository](https://github.com/TaskarCenterAtUW/mapping-momentum) and the [GitHub CLI](https://cli.github.com/) (`gh`), signed in to GitHub

If the account cannot open a workspace, ask an administrator of its project group to add the account. Refer to [TDEI Portal > Members](../../../tdei/portal/user-manual/members.md).

---

### Install Mapping Momentum

1. Open PowerShell and clone the repository:

    ```powershell
    git clone https://github.com/TaskarCenterAtUW/mapping-momentum
    cd mapping-momentum
    ```

2. Run the setup script:

    ```powershell
    python utilities/initial_setup.py
    ```

    The script installs the dependencies in a virtual environment, the Chromium browser used to check reports, and the axe-core accessibility checker. It ends with `The local report check will find the axe-core asset automatically.`

3. Activate the virtual environment:

    ```powershell
    Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
    .\.venv\Scripts\Activate.ps1
    ```

4. Confirm that the command works:

    ```powershell
    mapping-momentum --help
    ```

!!! info "Each time you return"

    Run every command in this manual from the repository's root folder. Activate the virtual environment again whenever you open a new PowerShell window.

---

### Sign In to TDEI

Commands that read a workspace ask for your TDEI username and password when they start. The password is not shown as you type it.

To avoid typing them each time, set both environment variables for the environment you use:

| Environment | Username variable        | Password variable        |
| :---------- | :----------------------- | :----------------------- |
| Production  | `MM_TDEI_USERNAME_PROD`  | `MM_TDEI_PASSWORD_PROD`  |
| Stage       | `MM_TDEI_USERNAME_STAGE` | `MM_TDEI_PASSWORD_STAGE` |
| Development | `MM_TDEI_USERNAME_DEV`   | `MM_TDEI_PASSWORD_DEV`   |

Set both variables or neither. If only one is set, the command stops with an error.

!!! warning "Protect your credentials"

    Load the variables from a password manager or another secret store. Do not put credentials in a config file, a command, or a log.

---

### Try It Without an Account

The repository includes two made-up events that need no sign-in or internet connection. To make a report from the larger one, run:

```powershell
python example/run_offline.py --config example/maximal --output-dir local-output/example
```

Then open `local-output/example/events/example-maximal/aviv-scoutroute/index.html` in a web browser. The map needs an internet connection, and the sample's slideshow and video are placeholders that do not load.

---

Previous: [Aggregate Reports](aggregate-reports.md)

Next: [Event Configuration](event-configuration.md)
