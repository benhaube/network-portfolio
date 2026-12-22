---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: services/youtube-dl
title: yt-dlp Web-UI
subtitle: Download Videos from YouTube
description: A Web UI and RPC server for 'yt-dlp'.
status: inactive
tags:
  - Container
  - Download
  - Inactive
  - Service
  - Video
hide:
  - toc
---

![YouTube-DL Icon](../assets/icons/youtube-dl-light.svg#only-light){ width=200 }
![YouTube-DL Icon](../assets/icons/youtube-dl-dark.svg#only-dark){ width=200 }

# yt-dlp Web-UI

_Download Videos from YouTube_

[GitHub&ensp;:brands-github:](https://github.com/marcopiovanello/yt-dlp-web-ui){ .md-button .md-button--primary }&emsp;[Documentation&ensp;:symbols-files:](https://github.com/marcopiovanello/yt-dlp-web-ui/wiki){ .md-button .md-button--primary }

---

![yt-dlp Web-UI homepage](../assets/screenshots/yt-dlp-webui-light.png#only-light){ width=400 align=right .on-glb }
![yt-dlp Web-UI homepage](../assets/screenshots/yt-dlp-webui-dark.png#only-dark){ width=400 align=right .on-glb }

## :symbols-info:&ensp;Overview

High performance extendable Web-UI and RPC server for `yt-dlp` with low impact on resources.

![status badge](https://uptime.rac3r4life.online/api/badge/91/status){ style='vertical-align: middle;' }&ensp;![uptime badge](https://uptime.rac3r4life.online/api/badge/91/uptime){ style='vertical-align: middle;' }&ensp;![release badge](https://img.shields.io/github/v/release/marcopeocchi/yt-dlp-web-ui?label=Release&color=C0382D){ style='vertical-align: middle;' }

**Port(s)**

- `3033`
{ .no-bullets }

**URL / Access**

- <http://storage-server.internal:3033>
{ .no-bullets }
- <http://storage-server-2.internal:3033>
{ .no-bullets }

**Credentials**

-   [:services-authentik:&ensp;Authentik OAuth](https://auth.rac3r4life.online){ external-link }
{ .no-bullets }
-   [:services-bitwarden:&ensp;Bitwarden](https://vault.bitwarden.com "Bitwarden Web Vault"){ external-link }
{ .no-bullets }
    - Local Network&ensp;:symbols-move-right:&ensp;"yt-dlp-webui"

## :symbols-package-search:&ensp;Deployment Details

| Host Device                                                          | Method                                    | Container Name | Image                                   | Status { data-sort-method="none" }                                                                              | Port(s) |
| :------------------------------------------------------------------- | :---------------------------------------- | :------------- | :-------------------------------------- | :-------------------------------------------------------------------------------------------------------------- | :------ |
| [:symbols-server-nas:&nbsp;ZimaOS NAS](../02_hardware/zimaos_nas.md) | :symbols-container:&nbsp;Docker Container | `yt-dlp-webui` | `ghcr.io/marcopiovanello/yt-dlp-web-ui` | ![status badge](https://uptime.rac3r4life.online/api/badge/91/status?label=){ style='vertical-align: middle;' } | `3033`  |

---

## :symbols-settings:&ensp;Configuration

--8<-- "managed-by-arcane.md"

### :symbols-folder-git-2:&ensp;Data Directories

| Contents            | Path                                                                  |
| :------------------ | :-------------------------------------------------------------------- |
| Docker Compose File | `/media/nvme0n1p1/AppData/dockge/stacks/yt-dlp-webui/compose.yaml`    |
| Application Data    | `/media/nvme0n1p1/AppData/dockge/stacks/yt-dlp-webui/data`            |
| Configuration File  | `/media/nvme0n1p1/AppData/dockge/stacks/yt-dlp-webui/data/config.yml` |

### :symbols-wrench:&ensp;Preparation

1.  Create the configuration directory:

    ``` bash linenums="1"
    sudo mkdir -p /DATA/AppData/dockge/stacks/yt-dlp-webui/data
    ```

2.  Enter that directory and create the `config.yml` configuration file:

    ``` bash linenums="1"
    cd /DATA/AppData/dockge/stacks/yt-dlp-webui/data
    sudo nano config.yml
    ```

3.  Paste the following code into the file, then save and close:

    ``` yaml { .mono-title title="../AppData/dockge/stacks/yt-dlp-webui/data/config.yml" hl_lines="12 15 16" }
    --8<-- "yt-dlp-webui-config.yml"
    ```

    1. Replace with a strong password for your user.

4.  Start the container with the Docker compose file, then run this command to obtain your JWT:

    ``` bash linenums="1"
    curl -X POST "http://storage-server.internal:3033/auth/login" \
      -H "Content-Type: application/json" \
      -d '{"username":"your-username","password":"your-password"}'  # (1)!
    ```

    1. Replace **"your-username"** and **"your-password"** with the values you set in your configuration file, `config.yml`.

5.  Paste the JWT into the environment variable, `JWT_SECRET`, in your Docker compose file and restart the container.

### :symbols-file-code-corner:&ensp;Docker Compose File

``` yaml { .mono-title title="../AppData/dockge/stacks/yt-dlp-webui/compose.yaml" linenums="1" }
--8<-- "yt-dlp.yml"
```

1. Replace with the directory on your host system where you want the videos to be downloaded.
2. **Optional:** Setting the directory for the configuration file is optional, but recommended. Create the configuration file, `config.yml`, in the directory on the host system.
3. Replace with the JWT you obtained with the command above.
