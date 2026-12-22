---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: symbols/folder-tree
title: SMB
subtitle: Server Message Block
description: Samba is an open-source software suite that has, since 1992, provided file and print services to all manner of SMB / CIFS clients, including the numerous versions of Microsoft Windows operating systems.
tags:
  - Active
  - Backup
  - File Share
  - Native
  - Remote Access
  - Service
hide:
  - toc
---

![Lucide 'folder-tree' icon](../assets/icons/folder-tree.svg){ width=200 }

# SMB

_Server Message Block_

[Documentation&ensp;:symbols-files:](https://wiki.samba.org/index.php/Main_Page){ .md-button .md-button--primary }

---

![ZimaOS Files SMB shares](../assets/screenshots/zimaos-files-smb-light.png#only-light){ width=400 align=right .on-glb }
![ZimaOS Files SMB shares](../assets/screenshots/zimaos-files-smb-dark.png#only-dark){ width=400 align=right .on-glb }

## :symbols-info:&ensp;Overview

Samba is an open-source software suite that has, since 1992, provided file and print services to all manner of SMB / CIFS clients, including the numerous versions of Microsoft Windows operating systems.

![status badge](https://uptime.rac3r4life.online/api/badge/106/status){ style='vertical-align: middle;' }&ensp;![uptime badge](https://uptime.rac3r4life.online/api/badge/106/uptime){ style='vertical-align: middle;' }&ensp;![release badge](https://img.shields.io/badge/Release-v3.1.1-0091EC){ style='vertical-align: middle;' }

**Port(s)**

- `445`
{ .no-bullets }

**URL / Access**

-   :symbols-router:&ensp;ASUS RT-BE92U
{ .no-bullets }
    - `\\asusrouter.internal\`
-   :symbols-server:&ensp;Pi 4B Server
{ .no-bullets }
    - `\\pi-server.internal\smb-share`
-   :symbols-server-nas:&ensp;ZimaOS NAS
{ .no-bullets }
    - `\\storage-server.internal\nvme0n1p1`
    - `\\storage-server.internal\Quick-Storage`

**Credentials**

-   [:services-bitwarden:&ensp;Bitwarden](https://vault.bitwarden.com "Bitwarden Web Vault"){ external-link }
{ .no-bullets }
    - Local Network&ensp;:symbols-move-right:&ensp;"Asus Router"
    - Local Network&ensp;:symbols-move-right:&ensp;"Pi 4B Server (admin)"
    - Local Network&ensp;:symbols-move-right:&ensp;"ZimaOS NAS (admin)"
    - Local Network&ensp;:symbols-move-right:&ensp;"ZimaOS NAS (bhaube)"
    - Local Network&ensp;:symbols-move-right:&ensp;"ZimaOS NAS (rpereira)"

## :symbols-package-search:&ensp;Deployment Details

| Host Device                                                            | Method                          | Container Name | Image | Status { data-sort-method="none" }                                                                               | Port(s) |
| :--------------------------------------------------------------------- | :------------------------------ | :------------- | :---- | :--------------------------------------------------------------------------------------------------------------- | :------ |
| [:symbols-router:&nbsp;ASUS RT-BE92U](../02_hardware/asus_rt-be92u.md) | :symbols-tux:&nbsp;Native Linux | `-`            | `-`   | ![status badge](https://uptime.rac3r4life.online/api/badge/107/status?label=){ style='vertical-align: middle;' } | `445`   |
| [:symbols-server:&nbsp;Pi 4B Server](../02_hardware/pi_4b_server.md)   | :symbols-tux:&nbsp;Native Linux | `-`            | `-`   | ![status badge](https://uptime.rac3r4life.online/api/badge/108/status?label=){ style='vertical-align: middle;' } | `445`   |
| [:symbols-server-nas:&nbsp;ZimaOS NAS](../02_hardware/zimaos_nas.md)   | :symbols-tux:&nbsp;Native Linux | `-`            | `-`   | ![status badge](https://uptime.rac3r4life.online/api/badge/109/status?label=){ style='vertical-align: middle;' } | `445`   |

---

## :symbols-settings:&ensp;Configuration

### :symbols-server:&ensp;Pi 4B Server

``` linuxconfig { .mono-title title="/etc/samba/smb.conf" linenums="1" }
--8<-- "smb-pi-4b.conf"
```

### :symbols-server-nas:&ensp;ZimaOS NAS

``` linuxconfig { .mono-title title="/etc/samba/smb.conf" linenums="1" }
--8<-- "smb-zima.conf"
```

#### User Configuration Files

``` linuxconfig { .mono-title title="/etc/samba/casa.admin.conf" linenums="1" }
--8<-- "casa.admin.conf"
```

``` linuxconfig { .mono-title title="/etc/samba/casa.bhaube.conf" linenums="1" }
--8<-- "casa.bhaube.conf"
```

``` linuxconfig { .mono-title title="/etc/samba/casa.rpereira.conf" linenums="1" }    
--8<-- "casa.rpereira.conf"
```
