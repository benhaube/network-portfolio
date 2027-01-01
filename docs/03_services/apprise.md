---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: services/apprise
title: Apprise Server
subtitle: Notification API
description: A lightweight REST framework that wraps the Apprise Notification Library.
status: new
tags:
  - Active
  - Container
  - Infrastructure
  - Monitor
  - New
  - Notify
  - Service
hide:
  - toc
---

![Apprise Icon](../assets/icons/apprise.svg){ width=200 }

# Apprise Server

_Notification API_

[GitHub&ensp;:brands-github:](https://github.com/caronc/apprise-api){ .md-button .md-button--primary }&emsp;[Documentation&ensp;:symbols-files:](https://appriseit.com/api/){ .md-button .md-button--primary }

---

![Service screenshot](../assets/screenshots/apprise-light.png#only-light){ width=400 align=right .on-glb }
![Service screenshot](../assets/screenshots/apprise-dark.png#only-dark){ width=400 align=right .on-glb }

## :symbols-info:&ensp;Overview

Apprise provides one consistent notification interface for your apps, automation, and infrastructure. Generate an Apprise URL, send it through the API or core library, and deliver notifications to a large number of supported services.

![status badge](https://uptime.rac3r4life.online/api/badge/213/status){ style='vertical-align: middle;' }&ensp;![uptime badge](https://uptime.rac3r4life.online/api/badge/213/uptime){ style='vertical-align: middle;' }&ensp;![release badge](https://img.shields.io/github/v/tag/caronc/apprise-api?sort=semver&label=Release&color=35AAA2){ style='vertical-align: middle;' }

**Port(s)**

- `8100`
{ .no-bullets }

**URL / Access**

- <http://storage-server.internal:8100>
{ .no-bullets }
- <http://storage-server-2.internal:8100>
{ .no-bullets }

**Credentials**

-   [:services-bitwarden:&ensp;Bitwarden](https://vault.bitwarden.com "Bitwarden Web Vault"){ external-link }
{ .no-bullets }
    - Local Network&ensp;:symbols-move-right:&ensp;"Apprise"

## :symbols-package-search:&ensp;Deployment Details

| Host Device                                                          | Method                                    | Container Name | Image                   | Status { data-sort-method="none" }                                                                               | Port(s) |
| :------------------------------------------------------------------- | :---------------------------------------- | :------------- | :---------------------- | :--------------------------------------------------------------------------------------------------------------- | :------ |
| [:symbols-server-nas:&nbsp;ZimaOS NAS](../02_hardware/zimaos_nas.md) | :symbols-container:&nbsp;Docker Container | `apprise`      | `caronc/apprise:latest` | ![status badge](https://uptime.rac3r4life.online/api/badge/213/status?label=){ style='vertical-align: middle;' } | `8100`  |

---

## :symbols-settings:&ensp;Configuration

--8<-- "managed-by-arcane.md"

### :symbols-folder-git-2:&ensp;Data Directories

| Contents              | Path                                                          |
| :-------------------- | :------------------------------------------------------------ |
| Docker Compose File   | `/media/nvme0n1p1/AppData/dockge/stacks/apprise/compose.yaml` |
| Environment Variables | `/media/nvme0n1p1/AppData/dockge/stacks/apprise/.env`         |
| Saved Configurations  | `/media/nvme0n1p1/AppData/dockge/stacks/apprise/config`       |
| Uploaded Attachments  | `/media/nvme0n1p1/AppData/dockge/stacks/apprise/attach`       |

### :symbols-file-code-corner:&ensp;Docker Compose File

``` yaml { .mono-title title="../AppData/dockge/stacks/apprise/compose.yaml" } 
--8<-- "apprise.yaml"
```

### :symbols-file-type-corner:&ensp;Environment Variables

1.  Use the following command to create the `.env` file:

    ``` bash
    printf 'APPRISE_PASSWORD=changeme\nAPPRISE_WEB_AUTH_SECRET=%s\n' \
      "$(openssl rand -hex 32)" > .env
    chmod 600 .env
    ```

#### Example File

``` properties { .mono-title title="../AppData/dockge/stacks/apprise/.env" }
--8<-- "apprise.env"
```
