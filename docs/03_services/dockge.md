---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: services/dockge
title: Dockge
subtitle: Container Management
description: A fancy, easy-to-use, and reactive self-hosted Docker Compose stack-oriented manager.
status: inactive
tags:
  - Container
  - Dashboard
  - Download
  - Inactive
  - Service
  - Shell
  - Tools
hide:
  - toc
---

![Dockge Icon](../assets/icons/dockge.svg){ width=200 }

# Dockge

_Container Management_

[GitHub&ensp;:brands-github:](https://github.com/louislam/dockge){ .md-button .md-button--primary }&emsp;[Documentation&ensp;:symbols-files:](https://dockge.kuma.pet/){ .md-button .md-button--primary }

---

![Dockge homepage](../assets/screenshots/dockge-home.png){ width=400 align=right .on-glb }

## :symbols-info:&ensp;Overview

A fancy, easy-to-use, and reactive self-hosted Docker Compose stack-oriented manager.

![status badge](https://uptime.rac3r4life.online/api/badge/57/status){ style='vertical-align: middle;' }&ensp;![uptime badge](https://uptime.rac3r4life.online/api/badge/57/uptime){ style='vertical-align: middle;' }&ensp;![release badge](https://img.shields.io/github/v/release/louislam/dockge?label=Release&color=%2370C0FE){ style='vertical-align: middle;' }

**Port(s)**

- `5001`
{ .no-bullets }

**URL / Access**

-   :symbols-server:&ensp;Main Server:
{ .no-bullets }
    - <http://pi-server.internal:5001>
-   :symbols-hard-drive-upload:&ensp;Agents:
{ .no-bullets }
    - <http://pi-zero.internal:5001>
    - <http://debian-vm.internal:5001>
    - <http://storage-server.internal:5001>

**Credentials**

-   [:services-bitwarden:&ensp;Bitwarden](https://vault.bitwarden.com "Bitwarden Web Vault"){ external-link }
{ .no-bullets }
    - Local Network&ensp;:symbols-move-right:&ensp;"Dockge @ Debian Server"
    - Local Network&ensp;:symbols-move-right:&ensp;"Dockge @ Pi 4B Server"
    - Local Network&ensp;:symbols-move-right:&ensp;"Dockge @ Pi Zero Server"
    - Local Network&ensp;:symbols-move-right:&ensp;"Dockge @ ZimaOS NAS"

## :symbols-package-search:&ensp;Deployment Details

| Host Device                                                                    | Method                                    | Container Name    | Image               | Status { data-sort-method="none" }                                                                              | Port(s) |
| :----------------------------------------------------------------------------- | :---------------------------------------- | :---------------- | :------------------ | :-------------------------------------------------------------------------------------------------------------- | :------ |
| [:symbols-layers:&nbsp;Debian Server](../02_hardware/debian_server.md)         | :symbols-container:&nbsp;Docker Container | `dockge-dockge-1` | `louislam/dockge:1` | ![status badge](https://uptime.rac3r4life.online/api/badge/59/status?label=){ style='vertical-align: middle;' } | `5001`  |
| [:symbols-server:&nbsp;Pi 4B Server](../02_hardware/pi_4b_server.md)           | :symbols-container:&nbsp;Docker Container | `dockge-dockge-1` | `louislam/dockge:1` | ![status badge](https://uptime.rac3r4life.online/api/badge/51/status?label=){ style='vertical-align: middle;' } | `5001`  |
| [:symbols-server:&nbsp;Pi Zero 2W Server](../02_hardware/pi_zero_2w_server.md) | :symbols-container:&nbsp;Docker Container | `dockge-dockge-1` | `louislam/dockge:1` | ![status badge](https://uptime.rac3r4life.online/api/badge/58/status?label=){ style='vertical-align: middle;' } | `5001`  |
| [:symbols-server-nas:&nbsp;ZimaOS NAS](../02_hardware/zimaos_nas.md)           | :symbols-container:&nbsp;Docker Container | `dockge`          | `louislam/dockge:1` | ![status badge](https://uptime.rac3r4life.online/api/badge/60/status?label=){ style='vertical-align: middle;' } | `5001`  |

---

## :symbols-settings:&ensp;Configuration

### :symbols-folder-git-2:&ensp;Data Directories

#### Debian 13 Servers

| Contents            | Path                       |
| :------------------ | :------------------------- |
| Docker Compose File | `/opt/dockge/compose.yaml` |
| Dockge Database     | `/opt/dockge/data`         |
| Docker Stacks       | `/opt/stacks`              |

#### ZimaOS NAS

| Contents            | Path                                                    |
| :------------------ | :------------------------------------------------------ |
| Docker Compose File | `/DATA/.casaos/apps/big-bear-dockge/docker-compose.yml` |
| Dockge Database     | `/media/nvme0n1p1/AppData/dockge/data`                  |
| Docker Stacks       | `/media/nvme0n1p1/AppData/dockge/stacks`                |

### :symbols-monitor-arrow-down-corner:&ensp;Install Dockge

1.  Create the directories that store your stacks and stores Dockge's stack:

    ``` bash linenums="1"
    mkdir -p /opt/stacks /opt/dockge
    cd /opt/dockge
    ```

2.  Download the `compose.yaml` file:

    ``` bash linenums="1"
    curl https://raw.githubusercontent.com/louislam/dockge/master/compose.yaml --output compose.yaml
    ```

3.  Start the server:

    ``` bash linenums="1"
    docker compose up -d
    ```

    Dockge is now running on: `http://localhost:5001`

### :symbols-rotate-cw-clock:&ensp;Update Dockge

1.  To update Dockge, run the following commands:

    ``` bash linenums="1"
    cd /opt/dockge
    docker compose pull && docker compose up -d
    ```

### :symbols-file-code-corner:&ensp;Docker Compose File

#### Debian 13 Servers

``` yaml { .mono-title title="/opt/dockge/compose.yaml" linenums="1" }
--8<-- "dockge.yaml"
```

1.  If you want to use private registries you need to uncomment this line to share the auth file with Dockge.

2.  :symbols-triangle-alert:&nbsp;**READ CAREFULLY!**

    If you did it wrong, your data could end up writing into a WRONG PATH.

    - FULL path only, no relative path!
    - Left Stacks Path === Right Stacks Path.

3.  Tell Dockge the location of your stacks directory.

#### ZimaOS NAS

``` yaml { .mono-title title="/DATA/.casaos/apps/big-bear-dockge/docker-compose.yml" linenums="1" } 
--8<-- "dockge-zima.yaml"
```
