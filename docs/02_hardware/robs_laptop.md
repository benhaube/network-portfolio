---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: symbols/laptop-minimal
title: Rob's Laptop
subtitle: ASUS TUF Gaming A16
description: Rob's laptop PC, an ASUS TUF Gaming laptop, used for work and gaming.
tags: 
  - Hardware
  - Laptop 
  - Mobile
  - PC
  - Remote Access
  - Windows
hide:
  - toc
---

![Lucide 'laptop-minimal' icon](../assets/icons/laptop-minimal.svg){ width=200 }

# Rob's Laptop

_ASUS TUF Gaming A16_

[Windows Docs&ensp;:brands-microsoft:](https://support.microsoft.com/en-us/windows){ .md-button .md-button--primary }&emsp;[User Manual&ensp;:symbols-notebook-text:](../assets/manuals/FA507XI_User_Manual.pdf){ .md-button .md-button--primary }

---

![ASUS TUF Gaming A16 laptop](../assets/images/asus-tuf-gaming-a16.png){ width=400 align=right .no-shadow }

## :symbols-info:&ensp;Device Overview

Rob's laptop PC, an ASUS TUF Gaming laptop, used for work and gaming. A mobile device primarily connected to the Trusted Wi-Fi network _(SSID: `Home`)_. However, sometimes it has a 2.5 Gb/s Ethernet connection through the rack-mounted [Ugreen Switch](ugreen_switch.md#physical-overview){ data-preview }.

![status badge](https://uptime.rac3r4life.online/api/badge/209/status){ style='vertical-align: middle;' }&ensp;![uptime badge](https://uptime.rac3r4life.online/api/badge/209/uptime){ style='vertical-align: middle;' }&ensp;![windows version badge](https://img.shields.io/badge/Windows-11_Pro-0078d4?logo=data:image/svg+xml;base64,PHN2ZyBmaWxsPSIjMDA3OGQ0IiB2ZXJzaW9uPSIxLjEiIHZpZXdCb3g9IjAgMCAyNCAyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48cGF0aCBkPSJtMiAyaDkuNDczNnY5LjQ3MzZoLTkuNDczNnYtOS40NzM2bTkuNDczNiAyMGgtOS40NzM2di05LjQ3MzZoOS40NzM2djkuNDczNm0xMC41MjYtMjB2OS40NzM2aC05LjQ3MzZ2LTkuNDczNmg5LjQ3MzZtMCAyMGgtOS40NzM2di05LjQ3MzZoOS40NzM2eiIvPjwvc3ZnPgo=){ style='vertical-align: middle;' }

**Hostname**

- `ems1`
{ .no-bullets }

**OS / Firmware**

- [:brands-microsoft:&ensp;Windows 11 Pro](https://microsoft.com/windows){ external-link }
{ .no-bullets }

**Credentials**

-   [:services-bitwarden:&ensp;Bitwarden](https://vault.bitwarden.com "Bitwarden Web Vault"){ external-link }
{ .no-bullets }
    - Local Network&ensp;:symbols-move-right:&ensp;"PIN - Rob's Laptop PC"

### :symbols-brick-wall-shield:&ensp;Device Security

**Firmware**

- BIOS rollback protection
{ .no-bullets }
- IOMMU
{ .no-bullets }
- Pre-boot DMA protection
{ .no-bullets }
- SMAP
{ .no-bullets }
- Modern Standby
{ .no-bullets }
- TPM v2.0
{ .no-bullets }
- UEFI memory protection
{ .no-bullets }
- UEFI Secure Boot
{ .no-bullets }

**Software**

- :symbols-hard-drive-lock:&nbsp;Bitlocker drive encryption
{ .no-bullets }

**Biometric**

- :symbols-scan-face:&nbsp;IR Face Scan
{ .no-bullets }

### :symbols-map-pin:&ensp;Location

- <!-- material/tags { include: [Mobile] } -->
{ .no-bullets }

### :symbols-circuit-board:&ensp;Core Specs

| CPU                                            | Cores / Threads | CPU Freq. | RAM                      | GPU                                              | GPU Freq. | VRAM       |
| :--------------------------------------------- | :-------------- | :-------- | :----------------------- | :----------------------------------------------- | :-------- | :--------- |
| :brands-amd:&nbsp;Ryzen(r) 9 7940HS _(x86-64)_ | 8C / 16T        | 4.0 GHz   | 16 GB DDR5 _(4800 MT/s)_ | :brands-amd:&nbsp;Radeon(r) 780M                 | 2700 MHz  | _Shared_   |
| -                                              | -               | -         | -                        | :brands-nvidia:&nbsp;GeForce RTX 4070 _(mobile)_ | 2175 MHz  | 8 GB GDDR6 |

## :symbols-network:&ensp;Network Configuration

| Interface | Status { data-sort-method="none" }                                                                                  | IP Address { data-sort-method="dotsep" } | MAC Address         | Connected To                                                                                                             |
| :-------- | :------------------------------------------------------------------------------------------------------------------ | :--------------------------------------- | :------------------ | :----------------------------------------------------------------------------------------------------------------------- |
| Ethernet  | ![Ethernet status](https://uptime.rac3r4life.online/api/badge/208/status?label=){ style='vertical-align: middle;' } | `192.168.50.16`                          | `E8:9C:25:90:8B:11` | [:symbols-ethernet-port:&nbsp;Ugreen Switch](ugreen_switch.md#port-map){ data-preview } _(Port-1)_, Temporary connection |
| Wi-Fi     | ![Wi-Fi status](https://uptime.rac3r4life.online/api/badge/209/status?label=){ style='vertical-align: middle;' }    | `192.168.50.17`                          | `F8:54:F6:C1:88:D2` | [:symbols-wifi-lock:&nbsp;Home](asus_rt-be92u.md#wi-fi-networks){data-preview} _(VLAN50)_                                |

| Interface | VLAN { data-sort-method="number" } | FQDN | DNS Servers { data-sort-method="dotsep" } | Gateway { data-sort-method="dotsep" } |
| :-------- | :--------------------------------- | :--- | :---------------------------------------- | :------------------------------------ |
| Ethernet  | :symbols-shield:&nbsp;VLAN50       | `-`  | `192.168.50.6` `192.168.50.2`             | `192.168.50.1`                        |
| Wi-Fi     | :symbols-shield:&nbsp;VLAN50       | `-`  | `192.168.50.6` `192.168.50.2`             | `192.168.50.1`                        |

## :symbols-folder-tree:&ensp;Storage & Mounts

### :symbols-hard-drive:&ensp;Internal Drive(s)

| Mount Point | Drive Type | Drive Capacity { data-sort-method="filesize" } | Device Path                                                    | File System | Encryption                               |
| :---------- | :--------- | :--------------------------------------------- | :------------------------------------------------------------- | :---------- | :--------------------------------------- |
| `C:`        | NVMe SSD   | 926 GB                                         | `SCSI\DISK&VEN_NVME&PROD_WD_PC_SN560_SDDP\5&194EBDF0&0&000000` | `ntfs`      | :symbols-hard-drive-lock:&nbsp;BitLocker |

### :symbols-usb:&ensp;External / Attached

| Mount Point | Drive Type    | Drive Capacity { data-sort-method="filesize" } | Device Path | File System | Encryption |
| :---------- | :------------ | :--------------------------------------------- | :---------- | :---------- | :--------- |
| `N:`        | Network Drive | 1.81 TB                                        | `-`         | `ntfs`      | -          |

---

## :symbols-sticky-notes:&ensp;Maintenance & Notes

--8<-- "maintenance-rob-pc.md"
