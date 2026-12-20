# Bambu Printer Notifications

[![Release](https://img.shields.io/github/v/release/dabo53ck/bambu-printer-notifications-blueprint?label=release)](https://github.com/dabo53ck/bambu-printer-notifications-blueprint/releases)
[![Validate](https://github.com/dabo53ck/bambu-printer-notifications-blueprint/actions/workflows/validate.yml/badge.svg)](https://github.com/dabo53ck/bambu-printer-notifications-blueprint/actions/workflows/validate.yml)
[![Tests](https://github.com/dabo53ck/bambu-printer-notifications-blueprint/actions/workflows/tests.yml/badge.svg)](https://github.com/dabo53ck/bambu-printer-notifications-blueprint/actions/workflows/tests.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

A Home Assistant blueprint for the [Bambu Lab integration](https://github.com/greghesp/ha-bambulab)
that sends a mobile notification with a camera snapshot when your printer
finishes, faults or pauses on an error. The photo is taken before the build
plate lowers, and the message carries the file name, weight, progress, time
and, on a fault, the reason the printer reports.

<img src="docs/images/notification-example.png" alt="Print complete notification with snapshot" width="300">

> [!NOTE]
> **Not affiliated** with or endorsed by Bambu Lab. Bambu Lab and the printer
> names are trademarks of their owners.
>
> This blueprint was written with [Claude](https://claude.ai) (AI-assisted)
> and is reviewed and tested by the maintainer on a live Home Assistant instance.
> See [AI-DECLARATION.md](AI-DECLARATION.md) for details.

## Features

- **Early snapshot:** taken when the printer **stage** leaves the printing
  phase, not at a progress percentage. On a P1S that is roughly 40 seconds
  earlier, so the photo shows the print, not the plate on its way down. See
  [how it works](docs/how-it-works.md) for the measurements.
- **Snapshot light:** optionally switched on for the photo and restored
  afterwards.
- **Cleanup:** optionally, after a successful print, keep only the newest
  snapshots and delete the older ones.
- **Message:** file, weight, progress and time of day with seconds, in 24h or
  12h AM/PM.
- **Delivery:** pick your phones and tablets from a device picker. The
  notification carries the snapshot image, critical alerts and an "Open
  Printers" button.
- **Critical alerts:** iOS critical notifications with a time window,
  separately for success and fault.
- **Faults and pauses:** sticky notification with the reason the printer
  reports, persistent notification in Home Assistant, and your own actions. A
  print that pauses on an error (filament ran out) is reported as paused, not
  failed.
- **Custom actions:** any Home Assistant actions on success or on fault:
  indicator lights, smart plugs, scripts, more notifications.
- **Several printers:** one automation per printer. Snapshot files and
  notification tag are per automation.

## Requirements

- Home Assistant **2024.10.0** or newer
- The [Bambu Lab integration](https://github.com/greghesp/ha-bambulab) with your printer set up
- A camera entity for the printer
- A snapshot folder, see [Setup](#setup)
- The Home Assistant Companion App for notifications with images and critical alerts (optional)

## Installation

### One-click import

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fdabo53ck%2Fbambu-printer-notifications-blueprint%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fdabo53ck%2Fbambu_printer_notifications.yaml)

Needs the [My Home Assistant](https://my.home-assistant.io/) redirect, which is
on by default. Confirm with **Preview** → **Import**.

### Import via URL

**Settings → Automations & Scenes → Blueprints → Import blueprint**, then paste:

```text
https://github.com/dabo53ck/bambu-printer-notifications-blueprint/blob/main/blueprints/automation/dabo53ck/bambu_printer_notifications.yaml
```

Confirm with **Preview** → **Import**.

### Manual

1. Copy `blueprints/automation/dabo53ck/bambu_printer_notifications.yaml` to
   `/config/blueprints/automation/dabo53ck/bambu_printer_notifications.yaml`
2. **Settings → Automations & Scenes → Blueprints → ⋮ → Reload**

Coming from the upstream blueprint or an earlier version of this fork? See
[docs/migration.md](docs/migration.md).

## Setup

### 1. Create the snapshot folder

The blueprint writes one snapshot per print to a fixed folder, named after the
automation and the time the print ended. For an automation named
`automation.p1s_notify` and a print that ended on 25 November 2026 at 09:14:32:

```
File written by camera.snapshot:  /config/www/snapshots/p1s_notify_20261125_091432.jpg
URL used in the notification:     /local/snapshots/p1s_notify_20261125_091432.jpg
```

Home Assistant serves everything under `/config/www/` at the public path
`/local/`, which is why the two paths differ but point at the same file. It
also tells apps to cache those files for a month, so every print needs a new
name: with a fixed name the Companion App would keep showing an older print.

The files are not deleted on their own, at roughly 50 to 100 KB per print. To keep
only the newest ones, see
[Delete older snapshots](#3-optional-delete-older-snapshots).

**Home Assistant does not create the folder.** If it is missing, `camera.snapshot`
fails without stopping the automation: the notification arrives with a broken
image instead of a photo, and there is no error in the log that points at the
cause. Create it once:

- **File editor / Studio Code Server:** in `/config/www/`, create a folder named `snapshots`.
- **Samba share:** open `\\<your-ha-ip>\config\www\` and create `snapshots`.
- **Terminal / SSH:** `mkdir -p /config/www/snapshots`

### 2. Create the automation

**Settings → Automations & Scenes → Create Automation → Use Blueprint → Bambu
Printer Notifications.** Map your printer's entities (the pickers only offer
entities of the Bambu Lab integration), pick an `input_boolean` as the master
switch and pick the phones and tablets to notify.

### 3. Optional: delete older snapshots

Every print adds a snapshot file. The blueprint can delete the older ones after
a successful print and keep only the newest. Home Assistant has no action that
deletes files, so the blueprint calls a shell command for it, which you add once
to `configuration.yaml`. It serves every automation made from this blueprint:

```yaml
# Used by the "Bambu Printer Notifications" blueprint: after a successful
# print it deletes that automation's older snapshots in /config/www/snapshots
# and keeps the newest ones ("Snapshots to keep" in the automation).
# https://github.com/dabo53ck/bambu-printer-notifications-blueprint#readme
shell_command:
  bambu_snapshot_cleanup: >-
    sh -c 'ls -1 /config/www/snapshots/{{ prefix | slugify }}_[0-9][0-9][0-9][0-9][0-9][0-9][0-9][0-9]_[0-9][0-9][0-9][0-9][0-9][0-9].jpg 2>/dev/null | sort -r | tail -n +{{ [keep | int(0), 1] | max + 1 }} | while read -r f; do rm -f "$f"; done'
```

If `configuration.yaml` already has a `shell_command:` section, add only the
`bambu_snapshot_cleanup:` entry to it. Keep the name: the blueprint calls
exactly `shell_command.bambu_snapshot_cleanup`. Then restart Home Assistant.
From Home Assistant 2026.5 on, reloading is enough: **Shell Command** in the
**YAML** tab of **Developer tools** (named **Tools** from 2026.8).

Finally set **Snapshot Settings → Snapshots to keep** in your automation, for
example to `10`. After every successful print the automation keeps its 10
newest snapshots and deletes the rest.

What gets deleted, and what does not:

- Only files of this automation, named `<automation>_<YYYYMMDD>_<HHMMSS>.jpg`.
  Snapshots of other automations, the `<automation>.jpg` of versions up to
  v0.0.2 and anything else in the folder are left alone.
- The newest snapshot, the one in the notification, is always kept.
- Snapshots of faults are not deleted right away. They count towards the number
  and go at the next successful print.
- A notification that is still on your phone can lose its image once its file
  is deleted.

How the command works: it lists the automation's snapshots, newest first, skips
the first *Snapshots to keep* and deletes the rest. The blueprint passes the
automation name (`prefix`) and the number (`keep`). `slugify` keeps the name to
letters, digits and underscores, and `keep` is at least 1, so the command never
reaches other files and never deletes the newest snapshot. `sh -c` is needed
because Home Assistant runs a shell command with templates without a shell,
which would not understand the `|` pipes.

## Configuration

### Printer sensors

| Input | Entity of the Bambu Lab integration |
| ----- | ----------------------------------- |
| *Print status sensor* | states `running`, `finish`, `failed` |
| *Print error binary sensor* | turns on when the printer reports an error; its `error` attribute is the reason shown in the message |
| *Current stage sensor* | drives the primary trigger, **should be mapped** |
| *Progress sensor* | print progress in percent |
| *Printer name sensor* | printer name, used in the notification title |
| *Task name sensor* | name of the current job |
| *Print weight sensor* | weight in grams |
| *Printer camera* | your printer's camera |

### Snapshot settings

| Input | Default | What it does |
| ----- | ------- | ------------ |
| *Snapshot light (optional)* | *none* | Light switched on before the photo and restored afterwards. |
| *Snapshot light brightness (%)* | `100` | Brightness while the photo is taken. |
| *Snapshot delay (seconds)* | `1` | Wait for light warm-up or camera exposure. **Every second counts:** the plate starts lowering shortly after the print ends, so keep this at 0 or 1. |
| *Snapshots to keep* | `0` | After a successful print, keep this many of the automation's newest snapshots and delete the older ones. `0` keeps all. Needs the shell command from [Delete older snapshots](#3-optional-delete-older-snapshots). |

### Notification settings

| Input | Default | What it does |
| ----- | ------- | ------------ |
| *Notifications enabled* | *required* | `input_boolean` that must be on for anything to be sent. |
| *Devices* | *none* | Phones and tablets to notify, picked from your paired Companion App devices. |
| *Time format* | 24h | `24h` (`14:05:09`) or `12h` AM/PM (`02:05:09 PM`). Seconds are always shown. |

#### How a device becomes a notification

You pick devices, not notify services. For every device with a notify entity
the blueprint calls the Companion App's notify service, which the app names
after the device name it registered with: `notify.mobile_app_<device name>`
(slugified, e.g. *iPhone 17 Pro* becomes `notify.mobile_app_iphone_17_pro`).
Renaming the device or its notify entity in Home Assistant does not change that
name. The service carries what `notify.send_message` cannot: the snapshot
image, critical alerts and the "Open Printers" button.

If a device has no `notify.mobile_app_<device name>` service, the call fails
and shows up in the trace. The persistent notification and your custom actions are not
affected; devices later in the list are.

### Success notification settings

| Input | Default | What it does |
| ----- | ------- | ------------ |
| *Success notification type* | Normal | Normal / Critical / Never critical |
| *Success critical window start* | `07:00:00` | Only when the type is Critical. |
| *Success critical window end* | `21:00:00` | Only when the type is Critical. |

### Fault notification settings

| Input | Default | What it does |
| ----- | ------- | ------------ |
| *Fault notification type* | Critical | Normal / Critical / Never critical |
| *Fault critical window start* | `07:00:00` | Only when the type is Critical. |
| *Fault critical window end* | `21:00:00` | Only when the type is Critical. |

Identical start and end time means **never critical**. For critical around the
clock use `00:00:00` to `23:59:59`. A window that crosses midnight (`22:00` to
`06:00`) works.

#### Faults and pauses

There are three kinds of message:

| Title | When | Delivered as |
| ----- | ---- | ------------ |
| *Printer* **Print Complete** | the print finished | success settings |
| *Printer* **FAULT** | the print failed, or the printer reported an error | fault settings, sticky, persistent notification, fault actions |
| *Printer* **PAUSED** | the printer reported an error and paused the print, for example because the filament ran out | like a fault |

A pause waits for you to fix the problem and resume, so it is delivered like a
fault. If you cancel the print instead, a FAULT message follows.

Faults and pauses carry an `Error:` line with the reason the printer reports,
for example *AMS filament has run out. Please insert new filament into the same
AMS slot.* It comes from the `error` attribute of the print error binary sensor,
in the language Home Assistant runs in. It is read when the error is reported,
so it is still there when you resume quickly. Without a reason the line is left
out.

### Critical alert settings

| Input | Default | What it does |
| ----- | ------- | ------------ |
| *Critical alert sound* | `default` | iOS sound name. |
| *Critical alert volume* | `1.0` | From `0.0` to `1.0`. |

### Custom actions

*Actions on successful print (optional)* and *Actions on print fault
(optional)*: any Home Assistant actions, such as indicator lights, smart plugs,
scripts, more notification services, announcements, pausing other printers.

### Optional features

| Input | Default | What it does |
| ----- | ------- | ------------ |
| *Printers view path (optional)* | *empty* | Dashboard path such as `/lovelace/3d_printers`. Adds an "Open Printers" button. |

## Documentation

- [How it works](docs/how-it-works.md): why the stage sensor, run order, `mode: single`
- [Migrating](docs/migration.md): from the upstream blueprint or the earlier fork
- [Testing](docs/testing.md): test suite, CI and testing on a live Home Assistant
- [Changelog](CHANGELOG.md), [Contributing](CONTRIBUTING.md)

## Troubleshooting

Start with the trace: **Settings → Automations & Scenes → your automation → ⋮ →
Traces**. It shows which trigger fired, when, and where the run stopped.

- **The snapshot still shows the plate lowering:** the trigger should be your
  *Current stage sensor* and the `camera.snapshot` step should be within a few
  dozen milliseconds of it. If the trigger is the progress sensor instead, the
  stage sensor is not mapped or was unavailable. Also check *Snapshot delay
  (seconds)*.
- **The notification arrives minutes late:** look for a `wait_template` step
  that ran into its 10 minute timeout. That means the print status never
  reached `finish` or `failed`.
- **Two notifications per print:** should not happen. A run that shows
  `failed_single` is the expected, discarded second trigger, not a second
  notification.
- **The notification has a broken image:** `/config/www/snapshots/` is missing,
  see [Setup](#1-create-the-snapshot-folder). `camera.snapshot` runs with
  `continue_on_error`, so this is not logged as an error.
- **The image shows an earlier print:** up to v0.0.2 every print reused one file
  name, and the Companion App showed its cached copy of an earlier print. Since
  v0.1.0 every print has its own file. Files left over from earlier versions
  (`/config/www/snapshots/<automation>.jpg`) can be deleted.
- **"Action shell_command.bambu_snapshot_cleanup not found" in the trace:**
  *Snapshots to keep* is above 0, but the shell command is missing or not loaded
  yet. Add it as in [Delete older snapshots](#3-optional-delete-older-snapshots)
  and restart or reload. The notification and your custom actions are not
  affected.
- **Older snapshots are not deleted:** check that *Snapshots to keep* is above 0
  and that the print was successful: faults delete nothing. In the trace, the
  step *Delete older snapshots* should have run. If the command itself fails,
  the Home Assistant log shows
  `Error running command: … bambu_snapshot_cleanup …`.
- **"Action notify.mobile_app_xxx not found" in the trace:** the device has no
  Companion App notify service of that name, see
  [How a device becomes a notification](#how-a-device-becomes-a-notification).
  The persistent notification and your custom actions still run. Remove the
  device from *Devices*. If the app was registered again under another name, it
  is a new device: select that one instead.
- **No notification arrives, no error:** no device is selected, or the selected
  device has no `notify.*` entity. Open the device in Home Assistant and check
  that it has a notify entity.
- **The pickers show no entities:** they only offer entities of the Bambu Lab
  integration. Check that the integration is set up and the printer is online.

More questions: [Discussions](https://github.com/dabo53ck/bambu-printer-notifications-blueprint/discussions).
Bugs: [Issues](https://github.com/dabo53ck/bambu-printer-notifications-blueprint/issues).

## License

[MIT](LICENSE)

Based on [homeassistant-bambu-blueprints](https://github.com/HallyAus/homeassistant-bambu-blueprints)
by [@HallyAus](https://github.com/HallyAus), licensed
[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Thank you for the
foundation! Built on the [Bambu Lab integration](https://github.com/greghesp/ha-bambulab)
by [@greghesp](https://github.com/greghesp) and contributors.
