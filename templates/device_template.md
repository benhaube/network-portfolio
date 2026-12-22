---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: symbols/monitor-smartphone
title: Title
subtitle: Subtitle
description: Description
tags:
  - Hardware
  - Network
  - Server
hide:
  - toc
---

<!-- 
All page title icons on the site have been 
standardized for a uniform aesthetic with
icons that have many different shapes/sizes.

All service icons are 26x26 with a background 
rectangle that has a 4.5x4.5 border radius.
The service icon is sized so there is 2px
padding in the largest dimension.

Lucide icons are 28x28 with a background
rectangle that has a 4.85x4.85 border radius
to match the 26x26 icons. The Lucide icons
are larger to maintain the same 2px padding
while keeping `stroke-width="2"`.
-->

![Page Title Icon](../assets/icons/icon.svg){ width=200 }

# Title

_Subtitle_

[Button&ensp;:symbols-icon:](https://example.com){ .md-button .md-button--primary }&emsp;[Button&ensp;:symbols-icon:](https://example.com){ .md-button .md-button--primary }

---

<!--  
Use a transparent PNG device hero image to
display beside the Device Overview. 
The `.no-shadow` CSS selector removes the 
'box-shadow' that is applied to all other 
`.jpg`/`.jpeg` and `.png` images.
-->

![Device image](../assets/images/device.png){ width=400 align=right .no-shadow }

## :symbols-info:&ensp;Device Overview

Device description goes here.

![status badge](https://uptime.rac3r4life.online/api/badge/1/status){ style='vertical-align: middle;' }&ensp;![uptime badge](https://uptime.rac3r4life.online/api/badge/1/uptime){ style='vertical-align: middle;' }

**Hostname**

- `hostname`
{ .no-bullets }

**OS / Firmware**

- :os-icon:&nbsp;Operating System
{ .no-bullets }

**Credentials**

-   [:services-bitwarden:&ensp;Bitwarden](https://vault.bitwarden.com "Bitwarden Web Vault"){ external-link }
{ .no-bullets }
    - Folder&ensp;:symbols-move-right:&ensp;"Credential Entry"

### :symbols-brick-wall-shield:&ensp;Device Security

- Hardware / Software security features _(e.g., TPM2)_
{ .no-bullets }

### :symbols-map-pin:&ensp;Location

- <!-- material/tags { include: [Location] } -->
{ .no-bullets } 

### :symbols-circuit-board:&ensp;Core Specs

| CPU                  | Cores / Threads | CPU Freq. | RAM  | GPU | GPU Freq. | VRAM |
| :------------------- | :-------------- | :-------- | :--- | :-- | :-------- | :--- |
| CPU _(architecture)_ | #C / #T         | # GHz     | # GB | GPU | # MHz     | # GB |

### :symbols-network:&ensp;Network Configuration

| Interface | Status { data-sort-method="none" }                                                                              | IP Address { data-sort-method="dotsep" } | MAC Address         | Connected To                  |
| :-------- | :-------------------------------------------------------------------------------------------------------------- | :--------------------------------------- | :------------------ | :---------------------------- |
| enp7s0    | ![enp7s0 status](https://uptime.rac3r4life.online/api/badge/1/status?label=){ style='vertical-align: middle;' } | `x.x.x.x`                                | `XX:XX:XX:XX:XX:XX` | :symbols-ethernet-port:&nbsp; |

| Interface | VLAN   | FQDN               | DNS Servers { data-sort-method="none" } | Gateway { data-sort-method="dotsep" } |
| :-------- | :----- | :----------------- | :-------------------------------------- | :------------------------------------ |
| enp7s0    | VLAN50 | `example.internal` | `x.x.x.x` `x.x.x.x`                     | `x.x.x.1`                             |

### :symbols-folders:&ensp;Storage & Mounts

#### :symbols-hard-drive:&ensp;Internal Drive(s)

| Mount Point    | Drive Type | Drive Capacity { data-sort-method="filesize" } | Device Path | File System | Encryption |
| :------------- | :--------- | :--------------------------------------------- | :---------- | :---------- | :--------- |
| `/mount-point` | NVMe SSD   | 929 GB                                         | `/dev/path` | `btrfs`     | -          |

#### :symbols-usb:&ensp;External/Attached

| Mount Point    | Drive Type | Drive Capacity { data-sort-method="filesize" } | Device Path | File System | Encryption |
| :------------- | :--------- | :--------------------------------------------- | :---------- | :---------- | :--------- |
| `/mount-point` | NVMe SSD   | 929 GB                                         | `/dev/path` | `btrfs`     | -          |

### :symbols-cloud:&ensp;Services & Containers

#### :symbols-layers:&ensp;Virtualization

| OS                                       | Virtual NIC             | Virtual Disk Image | Status { data-sort-method="none" }                                                                             | Role / Notes { data-sort-method="none" } |
| :--------------------------------------- | :---------------------- | :----------------- | :------------------------------------------------------------------------------------------------------------- | :--------------------------------------- |
| :os-icon:&nbsp;[OS](https://example.com) | Virtual Network _(NAT)_ | `disk-image.qcow2` | ![status badge](https://uptime.rac3r4life.online/api/badge/1/status?label=){ style='vertical-align: middle;' } | -                                        |

#### :symbols-tux:&ensp;Native Linux

| Service                                                   | Port(s) { data-sort-method="number" } | Status { data-sort-method="none" }                                                                             | Role / Notes { data-sort-method="none" } |
| :-------------------------------------------------------- | :-----------------------------------: | :------------------------------------------------------------------------------------------------------------- | :--------------------------------------- |
| :services-icon:&nbsp;[Service](../03_Services/Service.md) |                `XXXX`                 | ![status badge](https://uptime.rac3r4life.online/api/badge/1/status?label=){ style='vertical-align: middle;' } | -                                        |

#### :symbols-container:&ensp;Docker

| Service                                                   | Port(s) { data-sort-method="number" } | Status { data-sort-method="none" }                                                                             | Role / Notes { data-sort-method="none" } |
| :-------------------------------------------------------- | :-----------------------------------: | :------------------------------------------------------------------------------------------------------------- | :--------------------------------------- |
| :services-icon:&nbsp;[Service](../03_Services/Service.md) |                `XXXX`                 | ![status badge](https://uptime.rac3r4life.online/api/badge/1/status?label=){ style='vertical-align: middle;' } | -                                        |

---

## :symbols-sticky-notes:&ensp;Maintenance & Notes

!!! config "Critical Configurations"

    Note any special tweaks here (e.g., "Do not update kernel," "SMB Multichannel enabled via conf file").

### :symbols-rotate-cw-clock:&ensp;Update Process

Update Process

### :symbols-cloud-upload:&ensp;Backup Policy

Backup policy
