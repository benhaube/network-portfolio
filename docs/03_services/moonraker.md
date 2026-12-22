---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: symbols/api
title: Moonraker
subtitle: The Klipper Web API
description: Moonraker is a Python 3 based web server that exposes APIs with which client applications may use to interact with the 3D printing firmware Klipper.
tags:
  - 3D-Printer
  - Active
  - Native
  - Remote Access
  - Service
hide:
  - toc
---

![Custom 'api' icon made with the Lucide design guidelines](../assets/icons/api.svg){ width=200 }

# Moonraker

_The Klipper Web API_

[GitHub&ensp;:brands-github:](https://github.com/Arksine/moonraker){ .md-button .md-button--primary }&emsp;[Documentation&ensp;:symbols-files:](https://moonraker.readthedocs.io/en/latest/){ .md-button .md-button--primary }

---

![Kacey (Creality K1C) 3D-Printer](../assets/pictures/kacey-3d-printer.jpg){ width=400 align=right .on-glb }

## :symbols-info:&ensp;Overview

Moonraker is a Python 3 based web server that exposes APIs with which client applications may use to interact with the 3D printing firmware, [Klipper](https://www.klipper3d.org/){ external-link }.

![status badge](https://uptime.rac3r4life.online/api/badge/174/status){ style='vertical-align: middle;' }&ensp;![uptime badge](https://uptime.rac3r4life.online/api/badge/174/uptime){ style='vertical-align: middle;' }&ensp;![release badge](https://img.shields.io/github/v/tag/Arksine/moonraker?label=Release){ style='vertical-align: middle;' }

**Port(s)**

- `7125`
{ .no-bullets }

**URL / Access**  

- <http://kacey.internal:7125>
{ .no-bullets }

**Credentials**

-   [:services-bitwarden:&ensp;Bitwarden](https://vault.bitwarden.com "Bitwarden Web Vault"){ external-link }
{ .no-bullets }
    - Local Network&ensp;:symbols-move-right:&ensp;"Fluidd (Creality K1C)"

## :symbols-package-search:&ensp;Deployment Details

| Host Device                                                                             | Method                          | Container Name | Image | Status { data-sort-method="none" }                                                                               | Port(s) |
| :-------------------------------------------------------------------------------------- | :------------------------------ | :------------- | :---- | :--------------------------------------------------------------------------------------------------------------- | :------ |
| [:symbols-printer-3d-nozzle:&nbsp;Kacey 3D-Printer](../02_hardware/kacey_3d-printer.md) | :symbols-tux:&nbsp;Native Linux | `-`            | `-`   | ![status badge](https://uptime.rac3r4life.online/api/badge/174/status?label=){ style='vertical-align: middle;' } | `7125`  |

---

## :symbols-settings:&ensp;Configuration

### :symbols-folder-git-2:&ensp;Data Directories

| Contents              | Path                                          |
| :-------------------- | :-------------------------------------------- |
| Helper-Script         | `/usr/data/helper-script/helper.sh`           |
| Moonraker Data        | `/usr/data/moonraker/`                        |
| Printer Config Files  | `/usr/data/printer-data/config/`              |
| Moonraker Config File | `/usr/data/printer-data/config/moonraker.cfg` |

### :symbols-monitor-arrow-down-corner:&ensp;Install

``` bash title="Setup Creality Helper Script" linenums="1"
--8<-- "install-helper-script.sh"
```

1. Enter the following command to download the Creality-Helper-Script to the `/usr/data/helper-script` directory.
2. Enter this command to run the Creality Helper Script.
3. If you encounter an issue to clone Helper Script repository, enter this command before cloning.

### :symbols-file-cog:&ensp;Config File

``` ini { .mono-title title="/usr/data/printer_data/config/moonraker.cfg" linenums="1" }
--8<-- "moonraker.cfg"
```

1. Remove `#` after this line to keep Creality Helper Script up to date.
2. Remove `#` after this line to enable camera configuration with Moonraker and replace `xxx.xxx.xxx.xxx` by your IP addresses.
3. Remove `#` after this line if you use Timelapse function and replace port `4408` by `4409` in `snapshoturl` if you use Mainsail.
4. Remove `#` after this line if you use Fluidd.
5. Remove `#` after this line if you use Mainsail.
6. Remove `#` after this line if you use Mobileraker Companion.
7. URL to the Spoolman instance. This parameter must be provided.
8. The interval, in seconds, between sync requests with the Spoolman server. The default is 5.
