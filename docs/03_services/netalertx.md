---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: services/netalertx
title: NetAlertX
subtitle: Centralized Network Visibility
description: Centralized network visibility and continuous asset discovery. Monitor devices, detect change, and stay aware across distributed networks.
tags:
  - Active
  - Container
  - Inventory
  - Monitor
  - Network
  - Service
  - Tools
hide:
  - toc
---

![NetAlertX logo](../assets/icons/netalertx-light.svg#only-light){ width=200 }
![NetAlertX logo](../assets/icons/netalertx-dark.svg#only-dark){ width=200 }

# NetAlertX

_Centralized Network Visibility_

[GitHub :brands-github:](https://github.com/netalertx/NetAlertX/){ .md-button .md-button--primary }&emsp;[Documentation :symbols-files:](https://docs.netalertx.com/){ .md-button .md-button--primary }

---

![NetAlertX devices table](../assets/screenshots/netalertx-devices-light.png#only-light){ width=400 align=right .on-glb }
![NetAlertX devices table](../assets/screenshots/netalertx-devices-dark.png#only-dark){ width=400 align=right .on-glb }

## :symbols-info:&ensp;Overview

Centralized network visibility and continuous asset discovery. Monitor devices, detect change, and stay aware across distributed networks.

![status badge](https://uptime.rac3r4life.online/api/badge/66/status){ style='vertical-align: middle;' }&ensp;![uptime badge](https://uptime.rac3r4life.online/api/badge/66/uptime){ style='vertical-align: middle;' }&ensp;![release badge](https://img.shields.io/github/v/release/netalertx/NetAlertX?label=Release&color=%23d40000){ style='vertical-align: middle;' }

**Port(s)**

- `20211`
{ .no-bullets }
- `20212`
{ .no-bullets }

**URL / Access**

- <http://storage-server.internal:20211>
{ .no-bullets }
- <http://storage-server-2.internal:20211>
{ .no-bullets }

**Credentials**

-   [:services-bitwarden:&ensp;Bitwarden](https://vault.bitwarden.com "Bitwarden Web Vault"){ external-link }
{ .no-bullets }
    - Local Network&ensp;:symbols-move-right:&ensp;"NetAlertX"

## :symbols-package-search:&ensp;Deployment Details

| Host Device                                                          | Method                                    | Container Name | Image                                | Status { data-sort-method="none" }                                                                              | Port(s)              |
| :------------------------------------------------------------------- | :---------------------------------------- | :------------- | :----------------------------------- | :-------------------------------------------------------------------------------------------------------------- | :------------------- |
| [:symbols-server-nas:&nbsp;ZimaOS-NAS](../02_hardware/zimaos_nas.md) | :symbols-container:&nbsp;Docker Container | `netalertx`    | `ghcr.io/netalertx/netalertx:latest` | ![status badge](https://uptime.rac3r4life.online/api/badge/66/status?label=){ style='vertical-align: middle;' } | `20211`&ensp;`20212` |

---

## :symbols-settings:&ensp;Configuration

--8<-- "managed-by-arcane.md"

### :symbols-folder-git-2:&ensp;Data Directories

| Contents            | Path                                                            |
| :------------------ | :-------------------------------------------------------------- |
| Docker Compose File | `/media/nvme0n1p1/AppData/dockge/stacks/netalertx/compose.yaml` |
| App Data            | `/media/nvme0n1p1/AppData/netalertx/`                           |

### :symbols-file-code-corner:&ensp;Docker Compose File

``` yaml { .mono-title title="../AppData/dockge/stacks/netalertx/compose.yaml" linenums="1" }
--8<-- "netalertx.yaml"
```

### :symbols-puzzle:&ensp;Loaded Plugins

NetAlertX supports additional plugins to extend its functionality, each with its own settings and options. Plugins can be loaded via the **General**&ensp;:symbols-move-right:&ensp;`LOADED_PLUGINS` setting. For custom plugin development, refer to the [Plugin development guide](https://docs.netalertx.com/PLUGINS_DEV/){ external-link }.

| Plugin ID   | Category       | Description { data-sort-method="none" }      |              Required { data-sort-reverse }              |
| :---------- | :------------- | :------------------------------------------- | :------------------------------------------------------: |
| `ARPSCAN`   | Device Scan    | Run ARP-scan on the current network          |                            -                             |
| `ASUSWRT`   | Importer       | Import connected devices from Asuswrt        |                            -                             |
| `AVAHISCAN` | Name Discovery | Avahi _(mDNS-based)_ name resolution         |                            -                             |
| `CSVBCKP`   | System         | CSV devices backup                           |                            -                             |
| `CUSTPROP`  | System         | Managing custom device property values       | <span aria-label="Yes" role="img">:symbols-check:</span> |
| `DBCLNP`    | System         | Database cleanup                             | <span aria-label="Yes" role="img">:symbols-check:</span> |
| `DIGSCAN`   | Name Discovery | Dig _(DNS)_ name resolution                  |                            -                             |
| `ICMP`      | Other          | ICMP _(ping)_ status checker                 |                            -                             |
| `INTRNT`    | Device Scan    | Internet _(WAN)_ IP address scanner          |                            -                             |
| `MAINT`     | System         | Maintenance of logs, etc.                    |                            -                             |
| `NEWDEV`    | System         | New device template                          | <span aria-label="Yes" role="img">:symbols-check:</span> |
| `NBTSCAN`   | Name Discovery | Nbtscan _(NetBIOS-based)_ name resolution    |                            -                             |
| `NMAP`      | Other          | Nmap port scanning & discovery               |                            -                             |
| `NSLOOKUP`  | Name Discovery | NSLookup _(DNS-based)_ name resolution       |                            -                             |
| `NTFPRCS`   | System         | Notification processing                      | <span aria-label="Yes" role="img">:symbols-check:</span> |
| `SETPWD`    | System         | Set the service password                     | <span aria-label="Yes" role="img">:symbols-check:</span> |
| `SMTP`      | Publisher      | Email notifications                          |                            -                             |
| `SYNC`      | Importer       | Sync & import from other NetAlertX instances | <span aria-label="Yes" role="img">:symbols-check:</span> |
| `UI`        | System         | User interface specific settings             | <span aria-label="Yes" role="img">:symbols-check:</span> |
| `VNDRPDT`   | System         | MAC address vendor database update           |                            -                             |

### :symbols-svg:&ensp;Custom Device Icons

NetAlertX allows users to add custom device and property SVG icons through the settings, but they need to be `base64` encoded first. Below is a file containing icons from the open-source Lucide project that are already `base64` encoded.

``` toml title="Base64 Encoded Lucide Icons" linenums="1" 
--8<-- "lucide_base64_encoded.txt"
```
