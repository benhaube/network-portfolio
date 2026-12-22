---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: services/syncthing-alt
title: Syncthing
subtitle: File Synchronization
description: Syncthing is a continuous file synchronization program. It synchronizes files between two or more computers.
tags:
  - Active
  - Backup
  - Container
  - File Share
  - Native
  - Service
  - Sync
hide:
  - toc
---

![Syncthing Icon](../assets/icons/syncthing-light.svg#only-light){ width=200 }
![Syncthing Icon](../assets/icons/syncthing-dark.svg#only-dark){ width=200 }

# Syncthing

_File Synchronization_

[GitHub&ensp;:brands-github:](https://github.com/syncthing/syncthing){ .md-button .md-button--primary }&emsp;[Documentation&ensp;:symbols-files:](https://docs.syncthing.net/){ .md-button .md-button--primary }

---

![Syncthing homepage on ZimaOS-NAS](../assets/screenshots/syncthing-zimaos-light.png#only-light){ width=400 align=right .on-glb }
![Syncthing homepage on ZimaOS-NAS](../assets/screenshots/syncthing-zimaos-dark.png#only-dark){ width=400 align=right .on-glb }

## :symbols-info:&ensp;Overview

Syncthing is a continuous file synchronization program. It synchronizes files between two or more computers.

![status badge](https://uptime.rac3r4life.online/api/badge/29/status){ style='vertical-align: middle;' }&ensp;![uptime badge](https://uptime.rac3r4life.online/api/badge/29/uptime){ style='vertical-align: middle;' }&ensp;![release badge](https://img.shields.io/github/v/release/syncthing/syncthing?label=Release&color=%230882c8){ style='vertical-align: middle;' }

**Port(s)**

- `8384` &mdash; _TCP_
{ .no-bullets }
- `22000` &mdash; _TCP & UDP_
{ .no-bullets }
- `21027` &mdash; _UDP_
{ .no-bullets }

**URL / Access**

-   :symbols-pc-case:&ensp;Ben's Desktop
{ .no-bullets }
    - <https://bens-workstation.internal:8384>
-   :symbols-laptop-minimal:&ensp;Ben's Laptop
{ .no-bullets }
    - <https://localhost:8384>
-   :symbols-smartphone:&ensp;Ben's Smartphone
{ .no-bullets }
    - <https://localhost:8384>
-   :symbols-layers:&ensp;Debian Server
{ .no-bullets }
    - <https://debian-vm.internal:8384>
-   :symbols-server:&ensp;Pi 4B Server
{ .no-bullets }
    - <https://pi-server.internal:8384>
-   :symbols-server:&ensp;Pi Zero 2W Server
{ .no-bullets }
    - <https://pi-zero.internal:8384>
-   :symbols-server-nas:&ensp;ZimaOS NAS&
{ .no-bullets }
    - <https://storage-server.internal:8384>
    - <https://storage-server-2.internal:8384>

**Credentials**

-   [:services-bitwarden:&ensp;Bitwarden](https://vault.bitwarden.com "Bitwarden Web Vault"){ external-link }
{ .no-bullets }
    - Local Network&ensp;:symbols-move-right:&ensp;"Syncthing @ bens-workstation"
    - Local Network&ensp;:symbols-move-right:&ensp;"Syncthing @ ben-laptop"
    - Local Network&ensp;:symbols-move-right:&ensp;"Syncthing @ bens-phone"
    - Local Network&ensp;:symbols-move-right:&ensp;"Syncthing @ debian-vm"
    - Local Network&ensp;:symbols-move-right:&ensp;"Syncthing @ pi-server"
    - Local Network&ensp;:symbols-move-right:&ensp;"Syncthing @ pi-zero"
    - Local Network&ensp;:symbols-move-right:&ensp;"Syncthing @ ZimaOS-NAS"

## :symbols-package-search:&ensp;Deployment Details

| Host Device                                                                     | Method                                    | Container Name | Image                          | Status { data-sort-method="none" }                                                                               | Port(s)                          |
| :------------------------------------------------------------------------------ | :---------------------------------------- | :------------- | :----------------------------- | :--------------------------------------------------------------------------------------------------------------- | :------------------------------- |
| [:symbols-pc-case:&nbsp;Ben's Desktop](../02_hardware/bens_desktop.md)          | :symbols-tux:&nbsp;Native Linux           | `-`            | `-`                            | ![status badge](https://uptime.rac3r4life.online/api/badge/199/status?label=){ style='vertical-align: middle;' } | `8384`&ensp;`22000`&ensp;`21027` |
| [:symbols-laptop-minimal:&nbsp;Ben's Laptop](../02_hardware/bens_laptop.md)     | :symbols-tux:&nbsp;Native Linux           | `-`            | `-`                            | ![status badge](https://uptime.rac3r4life.online/api/badge/201/status?label=){ style='vertical-align: middle;' } | `8384`&ensp;`22000`&ensp;`21027` |
| [:symbols-smartphone:&nbsp;Ben's Smartphone](../02_hardware/bens_smartphone.md) | :brands-android-2:&nbsp;Native Android    | `-`            | `-`                            | ![status badge](https://uptime.rac3r4life.online/api/badge/1/status?label=){ style='vertical-align: middle;' }   | `8384`&ensp;`22000`&ensp;`21027` |
| [:symbols-layers:&nbsp;Debian Server](../02_hardware/debian_server.md)          | :symbols-tux:&nbsp;Native Linux           | `-`            | `-`                            | ![status badge](https://uptime.rac3r4life.online/api/badge/54/status?label=){ style='vertical-align: middle;' }  | `8384`&ensp;`22000`&ensp;`21027` |
| [:symbols-server:&nbsp;Pi 4B Server](../02_hardware/pi_4b_server.md)            | :symbols-tux:&nbsp;Native Linux           | `-`            | `-`                            | ![status badge](https://uptime.rac3r4life.online/api/badge/27/status?label=){ style='vertical-align: middle;' }  | `8384`&ensp;`22000`&ensp;`21027` |
| [:symbols-server:&nbsp;Pi Zero 2W Server](../02_hardware/pi_zero_2w_server.md)  | :symbols-tux:&nbsp;Native Linux           | `-`            | `-`                            | ![status badge](https://uptime.rac3r4life.online/api/badge/28/status?label=){ style='vertical-align: middle;' }  | `8384`&ensp;`22000`&ensp;`21027` |
| [:symbols-server-nas:&nbsp;ZimaOS NAS](../02_hardware/zimaos_nas.md)            | :symbols-container:&nbsp;Docker Container | `syncthing`    | `linuxserver/syncthing:latest` | ![status badge](https://uptime.rac3r4life.online/api/badge/35/status?label=){ style='vertical-align: middle;' }  | `8384`&ensp;`22000`&ensp;`21027` |

---

## :symbols-settings:&ensp;Configuration

--8<-- "managed-by-arcane.md"

### :symbols-monitor-arrow-down-corner:&ensp;Install Commands

:    :brands-fedora:&ensp;Fedora / RHEL

    ``` bash linenums="1"
    sudo dnf install -y syncthing
    sudo systemctl enable syncthing@bhaube.service
    sudo systemctl start syncthing@bhaube.service
    ```

:    :brands-debian:&ensp;Debian 13 _(trixie)_

    ``` bash linenums="1"
    sudo apt install -y syncthing
    sudo systemctl enable syncthing@server-admin.service
    sudo systemctl start syncthing@server-admin.service
    ```

:    :services-zimaos:&ensp;ZimaOS

    ``` bash linenums="1"
    docker compose up -d
    ```

:    :brands-android-2:&ensp;Android

    [Syncthing-Fork&ensp;:brands-f-droid:](https://f-droid.org/packages/com.github.catfriend1.syncthingfork/){ .md-button }

### :symbols-file-code-corner:&ensp;Docker Compose File

``` yaml { .mono-title title="../AppData/dockge/stacks/syncthing/compose.yaml" linenums="1" }
--8<-- "syncthing-zima.yml"
```
