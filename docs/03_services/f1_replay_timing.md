---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: brands/f1
title: F1 Replay Timing
subtitle: All of the Data
description: Visualization of real-time track data and telemetry synced to F1 live and replays.
tags:
  - Active
  - Container
  - Service
hide:
  - toc
---

![F1 Replay Timing Icon](../assets/icons/f1-replay-timing.png){ .no-shadow width=200 }

# F1 Replay Timing

_All of the Data_

[GitHub&ensp;:brands-github:](https://github.com/adn8naiagent/F1ReplayTiming){ .md-button .md-button--primary }&emsp;[Issues&ensp;:symbols-circle-dot-dashed:](https://github.com/adn8naiagent/F1ReplayTiming/issues){ .md-button .md-button--primary }

---

![F1 Replay Timing race replay](../assets/screenshots/f1-replay-timing-race.png){ width=400 align=right .on-glb }

## :symbols-info:&ensp;Overview

Visualization of real-time track data and telemetry synced to F1 live and replays.

![status badge](https://uptime.rac3r4life.online/api/badge/80/status){ style='vertical-align: middle;' }&ensp;![uptime badge](https://uptime.rac3r4life.online/api/badge/80/uptime){ style='vertical-align: middle;' }&ensp;![release badge](https://img.shields.io/github/v/release/adn8naiagent/F1ReplayTiming?label=Release&color=%23e10600){ style='vertical-align: middle;' }

**Port(s)**

- `8000`
{ .no-bullets }

**URL / Access**

- <http://storage-server.internal:8000>
{ .no-bullets }
- <http://storage-server-2.internal:8000>
{ .no-bullets }

**Credentials**

-   [:services-bitwarden:&ensp;Bitwarden](https://vault.bitwarden.com "Bitwarden Web Vault"){ external-link }
{ .no-bullets }
    - Local Network&ensp;:symbols-move-right:&ensp;"F1 Replay Timing"

## :symbols-package-search:&ensp;Deployment Details

| Host Device                                                          | Method                                    | Container Name | Image                                        | Status { data-sort-method="none" }                                                                              | Port(s) |
| :------------------------------------------------------------------- | :---------------------------------------- | :------------- | :------------------------------------------- | :-------------------------------------------------------------------------------------------------------------- | :------ |
| [:symbols-server-nas:&nbsp;ZimaOS NAS](../02_hardware/zimaos_nas.md) | :symbols-container:&nbsp;Docker Container | `f1timing`     | `ghcr.io/adn8naiagent/f1replaytiming:latest` | ![status badge](https://uptime.rac3r4life.online/api/badge/80/status?label=){ style='vertical-align: middle;' } | `8000`  |

---

## :symbols-settings:&ensp;Configuration

--8<-- "managed-by-arcane.md"

### :symbols-folder-git-2:&ensp;Data Directories

| Contents                   | Path                                                                   |
| :------------------------- | :--------------------------------------------------------------------- |
| Docker Compose File        | `/media/nvme0n1p1/AppData/dockge/stacks/f1-replay-timing/compose.yaml` |
| Environment Variables File | `/media/nvme0n1p1/AppData/dockge/stacks/f1-replay-timing/.env`         |
| Service Data               | `f1data` _(Docker volume)_                                             |
| Service Cache              | `f1cache` _(Docker volume)_                                            |

### :symbols-file-code-corner:&ensp;Docker Compose File

``` yaml { .mono-title title="../AppData/dockge/stacks/f1-replay-timing/compose.yaml" linenums="1" }
--8<-- "f1-replay-timing.yaml"
```

### :symbols-file-type-corner:&ensp;Environment Variables

``` properties { .mono-title title="../AppData/dockge/stacks/f1-replay-timing/.env" linenums="1" }
--8<-- "f1-replay-timing.env"
```

1.  This is just an example. To generate a secret key, use the following command:

    ``` bash
    openssl rand -hex 32
    ```

2.  An F1TV "Access" or "Pro" account is required to download timing data.
