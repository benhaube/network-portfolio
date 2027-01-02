---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: services/peanut
title: PeaNUT
subtitle: Network UPS Tools
description: A tiny dashboard for network UPS tools.
status: new
tags:
  - Active
  - Container
  - Infrastructure
  - Monitor
  - NAS
  - New
  - Service
  - Tools
hide:
  - toc
---

![PeaNUT icon](../assets/icons/peanut.svg){ width=200 }

# PeaNUT

_Network UPS Tools_

[GitHub&ensp;:brands-github:](https://github.com/Brandawg93/PeaNUT){ .md-button .md-button--primary }&emsp;[Documentation&ensp;:symbols-files:](https://github.com/Brandawg93/PeaNUT/wiki){ .md-button .md-button--primary }

---

![Service screenshot](../assets/screenshots/peanut-light.png#only-light){ width=400 align=right .on-glb }
![Service screenshot](../assets/screenshots/peanut-dark.png#only-dark){ width=400 align=right .on-glb }

## :symbols-info:&ensp;Overview

A tiny dashboard for network UPS tools. PeaNUT is a user-friendly UI that can monitor UPS devices connected to your network via NUT, view real-time statistics and status of UPS devices, execute commands on UPS devices, and provide API access for integration with other tools.

![status badge](https://uptime.rac3r4life.online/api/badge/215/status){ style='vertical-align: middle;' }&ensp;![uptime badge](https://uptime.rac3r4life.online/api/badge/215/uptime){ style='vertical-align: middle;' }&ensp;![release badge](https://img.shields.io/github/v/tag/Brandawg93/PeaNUT?sort=semver&label=Release&color=FADA9D){ style='vertical-align: middle;' }

**Port(s)**

- `8280`
{ .no-bullets }

**URL / Access**

- <http://storage-server.internal:8280>
{ .no-bullets }
- <http://storage-server-2.internal:8280>
{ .no-bullets }

**Credentials**

-   [:services-bitwarden:&ensp;Bitwarden](https://vault.bitwarden.com "Bitwarden Web Vault"){ external-link }
{ .no-bullets }
    - Folder&ensp;:symbols-move-right:&ensp;"PeaNUT"

## :symbols-package-search:&ensp;Deployment Details

| Host Device                                                          | Method                                    | Container Name | Image                      | Status { data-sort-method="none" }                                                                               | Port(s) |
| :------------------------------------------------------------------- | :---------------------------------------- | :------------- | :------------------------- | :--------------------------------------------------------------------------------------------------------------- | :------ |
| [:symbols-server-nas:&nbsp;ZimaOS NAS](../02_hardware/zimaos_nas.md) | :symbols-container:&nbsp;Docker Container | `peanut`       | `brandawg93/peanut:latest` | ![status badge](https://uptime.rac3r4life.online/api/badge/215/status?label=){ style='vertical-align: middle;' } | `8280`  |

---

## :symbols-settings:&ensp;Configuration

--8<-- "managed-by-arcane.md"

### :symbols-folder-git-2:&ensp;Data Directories

| Contents              | Path                                                         |
| :-------------------- | :----------------------------------------------------------- |
| Docker Compose File   | `/media/nvme1n1p1/AppData/dockge/stacks/peanut/compose.yaml` |
| Environment Variables | `/media/nvme0n1p1/AppData/dockge/stacks/peanut/.env`         |
| Configuration File    | `./config/settings.yaml`                                     |
| User Credentials File | `./config/auth.yaml`                                         |

### :symbols-file-code-corner:&ensp;Docker Compose File

``` yaml { .mono-title title="../AppData/dockge/stacks/peanut/compose.yaml" } 
--8<-- "peanut.yaml"
```

### :symbols-file-type-corner:&ensp;Environment Variables

The `.env` file stores the variable, `AUTH_SECRET`. This is a 256-bit / 32-byte base64 encoded string that keeps browser sessions valid across restarts. The container will run without settings this variable, but browser sessions will need to re-authenticate every time the server or container restarts.

1.  Generate a random 256-bit / 32-byte base64 encoded string with the following command:

    ``` bash
    openssl rand -base64 32
    ```

2.  Create the `.env` file in the root directory of the stack, and paste the generated string with the variable `SECRET`:

    ``` properties { title="Example" }
    SECRET=FL1kiSSLMxy+19fPYf6jgNi+rZmRtP+jfp/fk7FzF+4=
    ```

### :symbols-file-cog: Config File

The container runs as UID/GID `1000:1000`. The host directory mounted at `/config` must be writable by that user — otherwise settings made in the web UI will not persist across restarts.

1.  If you see "EACCES: permission denied, access `/config`" in the logs, run the following command on the host server:

    ``` bash
    sudo chown -R 1000:1000 /path/to/config
    ```

2.  Alternatively, you can set `user: "<host-uid>:<host-gid>"` in the Docker Compose file to match the host dir owner.

    ??? note

        The `PUID` / `PGID` environment variables are not supported.

``` yaml { .mono-title title="./config/settings.yaml" }
--8<-- "peanut-settings.yaml"
```
