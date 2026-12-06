---
icon: services/glances
title: Glances
subtitle: An Eye on Your System
description: Glances an Eye on your system. A 'top' / 'htop' alternative for GNU / Linux, BSD, Mac OS and Windows operating systems.  
tags:
  - Active
  - Container
  - Monitor
  - Service
hide:
  - toc
---

![Glances Logo](../assets/icons/glances-light.svg#only-light){ width=200 }
![Glances Logo](../assets/icons/glances-dark.svg#only-dark){ width=200 }

# Glances

_An Eye on Your System_

[GitHub&ensp;:brands-github:](https://github.com/nicolargo/glances){ .md-button .md-button--primary }&emsp;[Documentation&ensp;:symbols-files:](https://glances.readthedocs.io/en/latest/){ .md-button .md-button--primary }

---

![Glances on ZimaOS-NAS](../assets/screenshots/glances-zimaos-nas-light.png#only-light){ width=400 align=right .on-glb }
![Glances on ZimaOS-NAS](../assets/screenshots/glances-zimaos-nas-dark.png#only-dark){ width=400 align=right .on-glb }

## :symbols-info:&ensp;Overview

Glances an Eye on your system. A `top` / `htop` alternative for GNU / Linux, BSD, Mac OS and Windows operating systems.  

![status badge](https://uptime.rac3r4life.online/api/badge/46/status)&ensp;![uptime badge](https://uptime.rac3r4life.online/api/badge/46/uptime)&ensp;![release badge](https://img.shields.io/github/v/release/nicolargo/glances?label=Release&color=%2357cb6a)

**Port(s)**

- `61208`
{ .no-bullets }

**URL / Access**

-   :symbols-server:&ensp;Pi 4B Server
{ .no-bullets }
    - <http://pi-server.internal:61208>
-   :symbols-server-nas:&ensp;ZimaOS NAS
{ .no-bullets }
    - <http://storage-server.internal:61208>
    - <http://storage-server-2.internal:61208>

## :symbols-package-search:&ensp;Deployment Details

| Host Device                                                          | Method                                    | Container Name | Image                           | Status { data-sort-method="none" }                                                                              | Port(s) |
| :------------------------------------------------------------------- | :---------------------------------------- | :------------- | :------------------------------ | :-------------------------------------------------------------------------------------------------------------- | :------ |
| [:symbols-server:&nbsp;Pi 4B Server](../02_hardware/pi_4b_server.md) | :symbols-container:&nbsp;Docker Container | `glances`      | `nicolargo/glances:latest`      | ![status badge](https://uptime.rac3r4life.online/api/badge/45/status?label=){ style='vertical-align: middle;' } | `61208` |
| [:symbols-server-nas:&nbsp;ZimaOS NAS](../02_hardware/zimaos_nas.md) | :symbols-container:&nbsp;Docker Container | `glances`      | `nicolargo/glances:latest-full` | ![status badge](https://uptime.rac3r4life.online/api/badge/44/status?label=){ style='vertical-align: middle;' } | `61208` |

---

## :symbols-settings:&ensp;Configuration

--8<-- "managed-by-arcane.md"

### :symbols-folder-git-2:&ensp;Data Directories

#### Pi 4B Server

| Contents              | Path                               |
| :-------------------- | :--------------------------------- |
| Glances Configuration | `/opt/stacks/glances/glances.conf` |
| Docker Compose File   | `/opt/stacks/glances/compose.yaml` |

#### ZimaOS NAS

| Contents              | Path                                                          |
| :-------------------- | :------------------------------------------------------------ |
| Glances Configuration | `/media/nvme0n1p1/AppData/dockge/stacks/glances/glances.conf` |
| Docker Compose File   | `/media/nvme0n1p1/AppData/dockge/stacks/glances/compose.yaml` |

### :symbols-file-code-corner:&ensp;Docker Compose File

#### Pi 4B Server

``` yaml { .mono-title title="/opt/stacks/glances/compose.yaml" }
--8<-- "glances-pi-4b.yml"
```

1. See all image tags here:&ensp;[Docker Hub](https://hub.docker.com/r/nicolargo/glances/tags){ external-link }
2. Please set to your local timezone _(or use local `${TZ}` environment variable if set on your host)_.

#### ZimaOS NAS

``` yaml { .mono-title title="../AppData/dockge/stacks/glances/compose.yaml" }
--8<-- "glances-zima.yml"
```
