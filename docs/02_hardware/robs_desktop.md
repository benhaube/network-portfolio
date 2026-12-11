---
icon: symbols/pc-case
title: Rob's Workstation
subtitle: High-Performance Desktop PC
description: Rob's main workstation PC located at his desk in the office upstairs.
tags:  
  - Desk
  - Desktop 
  - Hardware
  - Office
  - PC 
  - Windows
hide:
  - toc
---

![Lucide 'monitor-pc' icon](../assets/icons/monitor-pc.svg){ width=200 }

# Rob's Workstation

_High-Performance Desktop PC_

[Windows Docs&ensp;:brands-microsoft:](https://support.microsoft.com/en-us/windows){ .md-button .md-button--primary }&emsp;[User Manual&ensp;:symbols-notebook-text:](../assets/manuals/ASUS_H670-PRO_WIFI_D4_User_Manual.pdf){ .md-button .md-button--primary }&emsp;[UEFI Manual&ensp;:symbols-notebook-text:](../assets/manuals/ASUS_600_Series_UEFI_Manual.pdf){ .md-button .md-button--primary }

---

![Rob's Workstation — Corsair 4000D Airflow PC case](../assets/images/robs_desktop.png){ width=400 align=right .no-shadow }

## :symbols-info:&ensp;Device Overview

Rob's main workstation PC located at his desk in the office upstairs. Connected to the local network through the [TP-Link Switch](tp-link_switch.md#physical-overview){ data-preview }.

![status badge](https://uptime.rac3r4life.online/api/badge/206/status)&ensp;![uptime badge](https://uptime.rac3r4life.online/api/badge/206/uptime)&ensp;![windows version badge](https://img.shields.io/badge/Windows-11_Pro-0078d4?logo=data%3Aimage%2Fsvg%2Bxml%3Bcharset%3Dutf-8%2C%253Csvg%2520fill%253D%2522%25230078d4%2522%2520version%253D%25221.1%2522%2520viewBox%253D%25220%25200%252024%252024%2522%2520xmlns%253D%2522http%253A%252F%252Fwww.w3.org%252F2000%252Fsvg%2522%253E%253Cpath%2520d%253D%2522m2%25202h9.4736v9.4736h-9.4736v-9.4736m9.4736%252020h-9.4736v-9.4736h9.4736v9.4736m10.526-20v9.4736h-9.4736v-9.4736h9.4736m0%252020h-9.4736v-9.4736h9.4736z%2522%252F%253E%253C%252Fsvg%253E&logoColor=0078d4)

**Hostname**

- `Rob-Desktop`
{ .no-bullets }

**OS / Firmware**

- [:brands-microsoft:&ensp;Windows 11 Pro](https://microsoft.com/windows){ external-link }
{ .no-bullets }

**Credentials**

-   [:services-bitwarden:&ensp;Bitwarden](https://vault.bitwarden.com "Bitwarden Web Vault"){ external-link }
{ .no-bullets }
    - Local Network&ensp;:symbols-move-right:&ensp;"PIN - Rob's Desktop PC"

### :symbols-brick-wall-shield:&ensp;Device Security

**Firmware**

- IOMMU
{ .no-bullets }
- Pre-boot DMA protection
{ .no-bullets }
- SMAP
{ .no-bullets }
- SMM locked down
{ .no-bullets }
- TPM v2.0
{ .no-bullets }
- UEFI Secure Boot
{ .no-bullets }

**Software**

- :symbols-hard-drive-lock:&nbsp;Bitlocker drive encryption
{ .no-bullets }

### :symbols-map-pin:&ensp;Location

- <!-- material/tags { include: [Office, Desk] } -->
{ .no-bullets }

### :symbols-circuit-board:&ensp;Core Specs

| CPU                                              | Cores / Threads | CPU Freq. | RAM                     | GPU                                      | GPU Freq. | VRAM       |
| :----------------------------------------------- | :-------------- | :-------- | :---------------------- | :--------------------------------------- | :-------- | :--------- |
| :brands-intel:&nbsp;Core(r) i7 12700K _(x86-64)_ | 12C / 20T       | 5.0 GHz   | 32 GB DDR4 _(3600 MHz)_ | :brands-intel:&nbsp;UHD 770 Graphics     | 1500 MHz  | _Shared_   |
| -                                                | -               | -         | -                       | :brands-nvidia:&nbsp;GeForce(r) RTX 3070 | 1725 MHz  | 8 GB GDDR6 |

## :symbols-network:&ensp;Network Configuration

| Interface | Status { data-sort-method="none" }                                                                                  | IP Address { data-sort-method="dotsep" } | MAC Address         | Connected To                                                                                        |
| :-------- | :------------------------------------------------------------------------------------------------------------------ | :--------------------------------------- | :------------------ | :-------------------------------------------------------------------------------------------------- |
| Ethernet  | ![Ethernet status](https://uptime.rac3r4life.online/api/badge/205/status?label=){ style='vertical-align: middle;' } | `192.168.50.12`                          | `50:EB:F6:59:74:C3` | [:symbols-ethernet-port:&nbsp;TP-Link Switch](tp-link_switch.md#port-map){ data-preview } _(Port2)_ |
| Wi-Fi     | ![Wi-Fi status](https://uptime.rac3r4life.online/api/badge/206/status?label=){ style='vertical-align: middle;' }    | `192.168.50.13`                          | `70:A6:CC:B5:F5:4A` | [:symbols-wifi-lock:&nbsp;Home](asus_rt-be92u.md#wi-fi-networks){ data-preview } _(VLAN50)_         |

| Interface | VLAN { data-sort-method="number" } | FQDN | DNS Servers { data-sort-method="dotsep" } | Gateway { data-sort-method="dotsep" } |
| :-------- | :--------------------------------- | :--- | :---------------------------------------- | :------------------------------------ |
| Ethernet  | :symbols-shield:&nbsp;VLAN50       | `-`  | `192.168.50.6` `192.168.50.2`             | `192.168.50.1`                        |
| Wi-Fi     | :symbols-shield:&nbsp;VLAN50       | `-`  | `192.168.50.6` `192.168.50.2`             | `192.168.50.1`                        |

## :symbols-folder-tree:&ensp;Storage & Mounts

### :symbols-hard-drive:&ensp;Internal Drive(s)

| Mount Point | Drive Type | Drive Capacity { data-sort-method="filesize" } | Device Path                                                   | File System | Encryption                               |
| :---------- | :--------- | :--------------------------------------------- | :------------------------------------------------------------ | :---------- | :--------------------------------------- |
| `C:`        | NVMe SSD   | 464 GB                                         | `SCSI\DISK&VEN_NVME&PROD_SAMSUNG_SSD_970\5&345CC925&0&000000` | `ntfs`      | :symbols-hard-drive-lock:&nbsp;BitLocker |
| `D:`        | SATA HDD   | 1.81 TB                                        | `SCSI\DISK&VEN_WDC&PROD_WD2003FZEX-00SRL\4&E91BE7&0&050000`   | `ntfs`      | -                                        |
| `G:`        | NVMe SSD   | 931 GB                                         | `SCSI\DISK&VEN_NVME&PROD_SAMSUNG_SSD_980\5&EBD909B&0&000000`  | `ntfs`      | -                                        |

### :symbols-usb:&ensp;External / Attached

| Mount Point | Drive Type    | Drive Capacity { data-sort-method="filesize" } | Device Path | File System | Encryption |
| :---------- | :------------ | :--------------------------------------------- | :---------- | :---------- | :--------- |
| `N:`        | Network Drive | 1.81 TB                                        | `-`         | `ntfs`      | -          |

---

## :symbols-sticky-notes:&ensp;Maintenance & Notes

--8<-- "maintenance-rob-pc.md"
