---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: services/cloudflare-zero-trust
title: Cloudflared
subtitle: Reverse-Proxy Server
description: Contains the command-line client for Cloudflare Tunnel, a tunneling daemon that proxies traffic from the Cloudflare network to your origins. This daemon sits between Cloudflare network and your origin.
tags:
  - Active
  - Container
  - DNS
  - Infrastructure
  - Network
  - Remote Access
  - Service
hide:
  - toc
---

![Cloudflare Zero-Trust logo](../assets/icons/cloudflare-zero-trust-light.svg#only-light){ width=200 }
![Cloudflare Zero-Trust logo](../assets/icons/cloudflare-zero-trust-dark.svg#only-dark){ width=200 }

# Cloudflared

_Reverse-Proxy Server_

[GitHub&ensp;:brands-github:](https://github.com/cloudflare/cloudflared){ .md-button .md-button--primary }&emsp;[Documentation&ensp;:symbols-files:](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/){ .md-button .md-button--primary }&emsp;[Zero-Trust Dashboard&ensp;:services-cloudflare-zero-trust:](https://dash.cloudflare.com/login){ .md-button .md-button--primary }

---

![Cloudflare dashboard tunnels menu](../assets/screenshots/cloudflare-tunnels-light.png#only-light){ width=400 align=right .on-glb }
![Cloudflare dashboard tunnels menu](../assets/screenshots/cloudflare-tunnels-dark.png#only-dark){ width=400 align=right .on-glb }

## :symbols-info:&ensp;Overview

Contains the command-line client for Cloudflare Tunnel, a tunneling daemon that proxies traffic from the Cloudflare network to your origins. This daemon sits between Cloudflare network and your origin.

![status badge](https://uptime.rac3r4life.online/api/badge/65/status){ style='vertical-align: middle;' }&ensp;![uptime badge](https://uptime.rac3r4life.online/api/badge/65/uptime){ style='vertical-align: middle;' }&ensp;![cert expire badge](https://uptime.rac3r4life.online/api/badge/142/cert-exp){ style='vertical-align: middle;' }&ensp;![release badge](https://img.shields.io/github/v/release/cloudflare/cloudflared?label=Release&color=%23f4811f){ style='vertical-align: middle;' }

**Port(s)**

- :symbols-globe:&ensp;Outbound
{ .no-bullets }
    - `7844` &ndash; _TCP & UDP_
    - `443` &ndash; _TCP_
- :symbols-activity:&ensp;Local Metrics
{ .no-bullets }
    - `60123`

**Credentials**

- [:services-authentik:&ensp;Authentik OAuth](https://auth.rac3r4life.online){ external-link }
{ .no-bullets }
- [:brands-github:&ensp;GitHub OAuth](https://github.com/settings/developers){ external-link }
{ .no-bullets }
- [:services-bitwarden:&ensp;Bitwarden](https://vault.bitwarden.com "Bitwarden Web Vault"){ external-link }
{ .no-bullets }
    - Software&ensp;:symbols-move-right:&ensp;"Cloudflare Dashboard"
-   [:brands-ente-auth:&ensp;Ente Auth](https://auth.ente.com/login "Login – Ente Auth"){ external-link }
{ .no-bullets }
    - Software&ensp;:symbols-move-right:&ensp;"Cloudflare"
- 2FA / MFA
{ .no-bullets }
    - :symbols-key-fido2:&ensp;FIDO2 / WebAuthn
    - :symbols-clock-key:&ensp;TOTP

**Routes**

- :symbols-layers:&ensp;Debian Server
{ .no-bullets }
    - <https://healthchecks.rac3r4life.online>
- :symbols-server:&ensp;Pi 4B Server
{ .no-bullets }
    - <https://beszel.rac3r4life.online>
    - <https://home.rac3r4life.online> _(`CNAME` record only, Exposed with Home Assistant Cloud)_
    - <https://it-tools.rac3r4life.online>
    - <https://uptime.rac3r4life.online>
- :symbols-server-nas:&ensp;ZimaOS NAS
{ .no-bullets }
    - <https://auth.rac3r4life.online>
    - <https://gitea.rac3r4life.online>
    - <https://gotify.rac3r4life.online>
    - <https://homebox.rac3r4life.online>
    - <https://immich.rac3r4life.online>
    - <https://portfolio.rac3r4life.online>

## :symbols-package-search:&ensp;Deployment Details

| Host Device                                                            | Method                                    | Container Name      | Image                           | Status { data-sort-method="none" }                                                                              | Port(s) |
| :--------------------------------------------------------------------- | :---------------------------------------- | :------------------ | :------------------------------ | :-------------------------------------------------------------------------------------------------------------- | :------ |
| [:symbols-layers:&nbsp;Debian Server](../02_hardware/debian_server.md) | :symbols-container:&nbsp;Docker Container | `cloudflare-tunnel` | `cloudflare/cloudflared:latest` | ![status badge](https://uptime.rac3r4life.online/api/badge/99/status?label=){ style='vertical-align: middle;' } | `60123` |
| [:symbols-server:&nbsp;Pi 4B Server](../02_hardware/pi_4b_server.md)   | :symbols-container:&nbsp;Docker Container | `cloudflare-tunnel` | `cloudflare/cloudflared:latest` | ![status badge](https://uptime.rac3r4life.online/api/badge/64/status?label=){ style='vertical-align: middle;' } | `60123` |
| [:symbols-server-nas:&nbsp;ZimaOS NAS](../02_hardware/zimaos_nas.md)   | :symbols-container:&nbsp;Docker Container | `cloudflare-tunnel` | `cloudflare/cloudflared:latest` | ![status badge](https://uptime.rac3r4life.online/api/badge/61/status?label=){ style='vertical-align: middle;' } | `60123` |

---

## :symbols-settings:&ensp;Configuration

--8<-- "managed-by-arcane.md"

### :symbols-folder-git-2:&ensp;Data Directories

#### Debian

| Contents              | Path                                   |
| :-------------------- | :------------------------------------- |
| Docker Compose File   | `/opt/stacks/cloudflared/compose.yaml` |
| Environment Variables | `/opt/stacks/cloudflared/.env`         |

#### ZimaOS

| Contents              | Path                                                              |
| :-------------------- | :---------------------------------------------------------------- |
| Docker Compose File   | `/media/nvme0n1p1/AppData/dockge/stacks/cloudflared/compose.yaml` |
| Environment Variables | `/media/nvme0n1p1/AppData/dockge/stacks/cloudflared/.env`         |

### :symbols-file-code-corner:&ensp;Docker Compose Files

#### Debian Server

``` yaml { .mono-title title="/opt/stacks/cloudflared/compose.yaml" linenums="1" }
--8<-- "cloudflared-debian-vm.yaml"
```

#### Pi 4B Server

``` yaml { .mono-title title="/opt/stacks/cloudflared/compose.yaml" linenums="1" }
--8<-- "cloudflared-pi-server.yml"
```

#### ZimaOS NAS

``` yaml { .mono-title title="../AppData/dockge/stacks/cloudflared/compose.yaml" linenums="1" }
--8<-- "code/yaml/cloudflared-zimaos-nas.yaml"
```
