---
icon: symbols/smartphone
title: Ben's Smartphone
subtitle: Google Pixel 9 Pro
description: Ben's main mobile device. A Google Pixel 9 Pro connected to the Trusted Wi-Fi network.
tags:
  - Android
  - Hardware
  - Mobile
  - Remote Access
hide:
  - toc
---

![Lucide 'smartphone' icon](../assets/icons/smartphone.svg){ width=200 }

# Ben's Smartphone

_Google Pixel 9 Pro_

[Android Help&ensp;:brands-android-2:](https://support.google.com/android){ .md-button .md-button--primary }&emsp;[Device Support&ensp;:symbols-life-buoy:](https://store.google.com/us/my-devices?hl=en-US){ .md-button .md-button--primary }&emsp;[Pixel Care&thinsp;+&ensp;:symbols-shield-heart:](https://store.google.com/us/pixel-care?hl=en-US){ .md-button .md-button--primary }

---

![Google Pixel 9 Pro (Hazel)](../assets/images/google-pixel-9-pro.png){ width=300 align=right .no-shadow }

## :symbols-info:&ensp;Overview

Ben's main mobile device. A Google Pixel 9 Pro connected to the Trusted Wi-Fi network _(SSID: `Home`)_.

![android version badge](https://img.shields.io/badge/Android-v17-3DDC84?logo=data%3Aimage%2Fsvg%2Bxml%3Bcharset%3Dutf-8%2C%253Csvg%2520xmlns%253D%2522http%253A%252F%252Fwww.w3.org%252F2000%252Fsvg%2522%2520viewBox%253D%25220%25200%252024%252024%2522%2520fill%253D%2522none%2522%2520stroke%253D%2522%25233DDC84%2522%2520stroke-width%253D%25222%2522%2520stroke-linecap%253D%2522round%2522%2520stroke-linejoin%253D%2522round%2522%2520class%253D%2522lucide%2520lucide-android-icon%2520lucide-android%2522%253E%253Cpath%2520d%253D%2522M16%252010h.01%2522%252F%253E%253Cpath%2520d%253D%2522m18%25205%25202-3%2522%252F%253E%253Cpath%2520d%253D%2522M21%252014C21%25200%25203%25200%25203%252014z%2522%252F%253E%253Cpath%2520d%253D%2522M3%252014v7a1%25201%252045%2520001%25201h16a1%25201%2520135%2520001-1v-7%2522%252F%253E%253Cpath%2520d%253D%2522M6%25205%25204%25202%2522%252F%253E%253Cpath%2520d%253D%2522M8%252010h.01%2522%252F%253E%253C%252Fsvg%253E)

**Hostname**

- `ben-s-phone`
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

- :symbols-key-fido2:&nbsp;Titan M2 security chip _(FIDO2 / WebAuthn)_
{ .no-bullets }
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

| CPU                                                        | Cores / Threads       | CPU Freq.                                 | RAM           | GPU                         | GPU Freq. | VRAM   |
| :--------------------------------------------------------- | :-------------------- | :---------------------------------------- | :------------ | :-------------------------- | :-------- | :----- |
| :brands-google-tensor:&nbsp;Google Tensor G4 _(arm64-v8a)_ | 8C / 8T<br>3-Clusters | 4x 1950 MHz<br>3x 2600 MHz<br>1x 3105 MHz | 16 GB LPDDR5X | :brands-arm:&nbsp;Mali-G715 | -         | Shared |

## :symbols-network:&ensp;Network Configuration

| Interface | IP Address { data-sort-method="dotsep" } | MAC Address         | Connected To                                                                                |
| :-------- | :--------------------------------------- | :------------------ | :------------------------------------------------------------------------------------------ |
| Wi-Fi     | `DHCP`                                   | `08:8B:C8:4E:19:7B` | [:symbols-wifi-lock:&nbsp;Home](asus_rt-be92u.md#wi-fi-networks){ data-preview } _(VLAN50)_ |

| Interface | VLAN { data-sort-method="number" } | FQDN | DNS Servers { data-sort-method="dotsep" } | Gateway { data-sort-method="dotsep" } |
| :-------- | :--------------------------------- | :--- | :---------------------------------------- | :------------------------------------ |
| Wi-Fi     | :symbols-shield:&nbsp;VLAN50       | `-`  | `192.168.50.6` `192.168.50.2`             | `192.168.50.1`                        |

## :symbols-folder-tree:&ensp;Storage & Mounts

### :symbols-hard-drive:&ensp;Internal Drive(s)

| Mount Point | Drive Type | Drive Capacity { data-sort-method="filesize" } | Device Path | File System | Encryption                                          |
| :---------- | :--------- | :--------------------------------------------- | :---------- | :---------- | :-------------------------------------------------- |
| `N/A`       | UFS 3.1    | 128 GB                                         | `N/A`       | `N/A`       | :symbols-hard-drive-lock:&nbsp;Full-disk encryption |

### :symbols-usb:&ensp;External/Attached

| Mount Point | Drive Type | Drive Capacity { data-sort-method="filesize" } | Device Path | File System | Encryption |
| :---------- | :--------- | :--------------------------------------------- | :---------- | :---------- | :--------- |
| `-`         | -          | -                                              | `-`         | `-`         | -          |

## :symbols-cloud:&ensp;Services & Containers

### :symbols-layers:&ensp;Virtualization

| OS                                                                      | Virtual NIC | Virtual Disk Image | Role / Notes { data-sort-method="none" } |
| :---------------------------------------------------------------------- | :---------- | :----------------- | :--------------------------------------- |
| [:brands-debian:&nbsp;Debian](https://www.debian.org/){ external-link } | NAT         | `-`                | Android Virtualization Environment       |

### :brands-android-2:&ensp;Native Android

| Service                                                                | Port(s) { data-sort-method="number" } | Role / Notes { data-sort-method="none" } |
| :--------------------------------------------------------------------- | :-----------------------------------: | :--------------------------------------- |
| [:services-syncthing-alt:&nbsp;Syncthing](../03_services/syncthing.md) |        `8384` `22000` `21027`         | Open decentralized file synchronization. |

---

## :symbols-sticky-notes:&ensp;Maintenance & Notes

!!! config inline end "Critical Configurations"

    :symbols-waypoints:&ensp;**VPN**

    :   The [WireGuard](../03_services/wireguard_server.md) VPN is used for remote access to the LAN. The [ASUS RT-BE92U](asus_rt-be92u.md) wireless router is the primary server, and [ZimaOS NAS](zimaos_nas.md) is the backup server.

    :   The VPN is configured through the WireGuard application, and has both profiles loaded. The default profile connects to the ASUS router.

    :symbols-message-square-dot:&ensp;**Push Notifications**

    :   The [Gotify](../03_services/gotify.md) application is installed for instant push notifications regarding the essential network infrastructure. Log into the app with the "admin" user.

    :symbols-mail:&ensp;**Email Client**

    :   The standard Gmail app has been disabled and replaced with [Thunderbird](https://www.thunderbird.net/en-US/mobile/){ external-link }. Account and app settings are backed up to the [ZimaOS NAS](zimaos_nas.md) with [Syncthing](../03_services/syncthing.md).

    :symbols-calendar-sync:&ensp;**Calendar & Tasks Sync**

    :   The standard Google Calendar and Tasks applications are disabled and replaced with [Fossify Calendar](https://github.com/FossifyOrg/Calendar){ external-link } and [Tasks.org](https://tasks.org/){ external-link } _(Installed via F-Droid)_.

    :   Calendar and tasks synchronization is handled with the [DAVx5](https://www.davx5.com/){ external-link } application, and the calendar and tasks service is hosted by [Fastmail](https://fastmail.com){ external-link }.

### :symbols-rotate-cw-clock:&ensp;Update Process

#### Android OS

Android updates are automatic, but can also be performed manually through the system settings or via ADB. Google releases monthly security updates, quarterly feature updates, and yearly major version updates.

#### Applications

Most applications are installed / updated via the **Google Play Store**. Other FOSS applications are installed / updated via the **F-Droid** app store and the **Obtainium** application.

[Google Play&ensp;:brands-google-play:](https://play.google.com/store/apps){ .md-button }&emsp;[F-Droid&ensp;:brands-f-droid:](https://f-droid.org/){ .md-button }&emsp;[Obtainium&ensp;:brands-obtainium:](https://obtainium.imranr.dev/){ .md-button }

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

| Location        | Path                                      |
| :-------------- | :---------------------------------------- |
| Local Directory | `/backups`                                |
| NAS Directory   | `/media/Quick-Storage/Backup/Pixel-9-Pro` |
