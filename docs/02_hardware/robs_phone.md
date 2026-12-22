---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: symbols/smartphone
title: Rob's Smartphone
subtitle: Samsung Galaxy S25+
description: Rob's main mobile device. A Samsung Galaxy S25+ connected to the Trusted Wi-Fi network.
tags:
  - Android
  - Hardware
  - Mobile
  - Remote Access
hide:
  - toc
---

![Lucide 'smartphone' icon](../assets/icons/android-phone.svg){ width=200 }

# Rob's Smartphone

_Samsung Galaxy S25+_

[Android Help&ensp;:brands-android-2:](https://support.google.com/android){ .md-button .md-button--primary }&emsp;[Device Support&ensp;:symbols-life-buoy:](https://store.google.com/us/my-devices?hl=en-US){ .md-button .md-button--primary }

---

![Samsung Galaxy S25+ (Blue)](../assets/images/samsung-galaxy-s25+.png){ width=300 align=right .no-shadow }

## :symbols-info:&ensp;Device Overview

Rob's main mobile device. A Samsung Galaxy S25+ connected to the Trusted Wi-Fi network _(SSID: `Home`)_.

![android version badge](https://img.shields.io/badge/Android-v17-3DDC84?logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjM0REQzg0IiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCIgY2xhc3M9Imx1Y2lkZSBsdWNpZGUtYW5kcm9pZC1pY29uIGx1Y2lkZS1hbmRyb2lkIj48cGF0aCBkPSJNMTYgMTRoLjAxIi8+PHBhdGggZD0ibTE4IDkgMi0zIi8+PHBhdGggZD0iTTIyIDE4QzIyLjAwMiA0LjY0OCAxLjk5MiA0LjY4MiAyIDE4eiIvPjxwYXRoIGQ9Ik02IDkgNCA2Ii8+PHBhdGggZD0iTTggMTRoLjAxIi8+PC9zdmc+Cg==){ style='vertical-align: middle;' }

**Hostname**

- `robert-s-s25`
{ .no-bullets }

**OS / Firmware**

- [:brands-android-2:&ensp;Android](https://www.android.com/){ external-link }
{ .no-bullets }

**Credentials**

-   [:services-bitwarden:&ensp;Bitwarden](https://vault.bitwarden.com "Bitwarden Web Vault"){ external-link }
{ .no-bullets }
    - Email&ensp;:symbols-move-right:&ensp;"Google"

### :symbols-brick-wall-shield:&ensp;Device Security

**Software**

- :symbols-hard-drive-lock:&nbsp;Full-disk encryption
{ .no-bullets }
- :symbols-rectangle-ellipsis:&nbsp;8-digit PIN
{ .no-bullets }

**Biometric**

- :symbols-fingerprint-pattern:&nbsp;Fingerprint Scan
{ .no-bullets }
- :symbols-scan-face:&nbsp;Face Scan
{ .no-bullets }

### :symbols-map-pin:&ensp;Location

- <!-- material/tags { include: [Mobile] } -->
{ .no-bullets } 

### :symbols-circuit-board:&ensp;Core Specs

| CPU                                                       | Cores / Threads       | CPU Freq.                  | RAM           | GPU                               | GPU Freq. | VRAM   |
| :-------------------------------------------------------- | :-------------------- | :------------------------- | :------------ | :-------------------------------- | :-------- | :----- |
| :brands-snapdragon:&nbsp;Snapdragon 8 Elite _(arm64-v8a)_ | 8C / 8T<br>2-Clusters | 2x 4.47 GHz<br>6x 3.53 GHz | 12 GB LPDDR5X | :brands-qualcomm:&nbsp;Adreno 830 | 1200 MHz  | Shared |

## :symbols-network:&ensp;Network Configuration

| Interface | IP Address { data-sort-method="dotsep" } | MAC Address         | Connected To                                                                                |
| :-------- | :--------------------------------------- | :------------------ | :------------------------------------------------------------------------------------------ |
| Wi-Fi     | `DHCP`                                   | `1A:5C:54:48:81:37` | [:symbols-wifi-lock:&nbsp;Home](asus_rt-be92u.md#wi-fi-networks){ data-preview } _(VLAN50)_ |

| Interface | VLAN { data-sort-method="number" } | FQDN | DNS Servers { data-sort-method="none" } | Gateway { data-sort-method="dotsep" } |
| :-------- | :--------------------------------- | :--- | :-------------------------------------- | :------------------------------------ |
| Wi-Fi     | :symbols-shield:&nbsp;VLAN50       | `-`  | `192.168.50.6` `192.168.50.2`           | `192.168.50.1`                        |

## :symbols-folders:&ensp;Storage & Mounts

### :symbols-hard-drive:&ensp;Internal Drive(s)

| Mount Point | Drive Type | Drive Capacity { data-sort-method="filesize" } | Device Path | File System | Encryption                                          |
| :---------- | :--------- | :--------------------------------------------- | :---------- | :---------- | :-------------------------------------------------- |
| `-`         | UFS 4.0    | 256 GB                                         | `-`         | `-`         | :symbols-hard-drive-lock:&nbsp;Full-disk encryption |

### :symbols-usb:&ensp;External/Attached

| Mount Point | Drive Type | Drive Capacity { data-sort-method="filesize" } | Device Path | File System | Encryption |
| :---------- | :--------- | :--------------------------------------------- | :---------- | :---------- | :--------- |
| `-`         | -          | -                                              | `-`         | `-`         | -          |

---

## :symbols-sticky-notes:&ensp;Maintenance & Notes

!!! config inline end "Critical Configurations"

    :symbols-waypoints:&ensp;**VPN**

    :   The [WireGuard](../03_services/wireguard_server.md) VPN is used for remote access to the LAN. The [ASUS RT-BE92U](asus_rt-be92u.md) wireless router is the primary server, and [ZimaOS NAS](zimaos_nas.md) is the backup server.

    :   The VPN is configured through the WireGuard application, and has both profiles loaded. The default profile connects to the ASUS router.

### :symbols-rotate-cw-clock:&ensp;Update Process

#### Android OS

Android updates are automatic, but can also be performed manually through the system settings or via ADB. Samsung releases monthly security updates, quarterly feature updates, and yearly major version updates.

#### Applications

Most applications are installed / updated via the [Google Play Store](https://play.google.com/store/apps){ external-link }. Other FOSS applications are installed / updated via the [F-Droid](https://f-droid.org/){ external-link } app store and the [Obtainium](https://obtainium.imranr.dev/){ external-link } application.

### :symbols-cloud-upload:&ensp;Backup Policy

#### Cloud Backup

Google's cloud backup service is used to back up **device settings** and **apps & app data** for applications installed via the Google Play Store. Other backup services provided by Google, like photos, call history, and SMS / MMS & RCS messages are disabled to maintain privacy and control of sensitive data.

Backups of the user files stored on the **ZimaOS NAS** are then backed up to the cloud storage provider, [Backblaze B2](https://www.backblaze.com/cloud-storage){ external-link }, to maintain the [3-2-1 Backup Strategy](../01_infrastructure/disaster_recovery_plan.md#backup-strategy).

#### Photos & Videos

Photos and videos are backed up to the [ZimaOS NAS](zimaos_nas.md). The [Immich](../03_services/immich.md) application handles backup for photos and videos. The Google Photos application is disabled.

#### SMS / MMS & RCS

The [SMS Backup & Restore Pro](https://www.synctech.com.au/sms-backup-restore/){ external-link } application is responsible for backing up messages daily. The application creates a compressed archive of the messages in the directory, `/backups/SMS_Backup`, and [Syncthing](../03_services/syncthing.md) transfers them to the **ZimaOS NAS**.

#### Other Apps

Other applications that allow exporting settings / data are backed up to the **ZimaOS NAS** via **Syncthing**.

| Location        | Path                                     |
| :-------------- | :--------------------------------------- |
| Local Directory | `/backups`                               |
| NAS Directory   | `/media/Quick-Storage/Backup/Galaxy-S25` |
