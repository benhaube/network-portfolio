---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: symbols/printer-3d-nozzle
title: Kacey 3D-Printer
subtitle: Modified Creality K1C
description: The Creality K1C 3D-printer located in the office upstairs, and connected to the LAN through 2.4 GHz Wi-Fi. Affectionately, named 'Kacey' as a play on the model name, K1C. 
tags:
  - 3D-Printer
  - Hardware
  - Linux
  - Network
  - Office
  - Server
hide:
  - toc
---

![Custom 3D-printer nozzle icon using Lucide design guidelines](../assets/icons/creality-k1c-nozzle.svg){ width=200 }

# Kacey 3D-Printer

_Modified Creality K1C_

[Creality Docs&ensp;:brands-creality:](https://wiki.creality.com/en/k1-flagship-series){ .md-button .md-button--primary }&emsp;[Helper Script&ensp;:symbols-file-terminal:](https://guilouz.github.io/Creality-Helper-Script-Wiki/){ .md-button .md-button--primary }&emsp;[OrcaSlicer&ensp;:services-orca-slicer:](https://www.orcaslicer.com/){ .md-button .md-button--primary }

---

![Creality K1C — 3D printer](../assets/images/creality-k1c-3d-printer.png){ width=400 align=right .no-shadow }

## :symbols-info:&ensp;Device Overview

The Creality K1C 3D-printer located in the office upstairs, and connected to the local network through 2.4 GHz Wi-Fi _(SSID: `Home`)_. Affectionately, named 'Kacey' as a play on the model name, K1C.

![status badge](https://uptime.rac3r4life.online/api/badge/169/status){ style='vertical-align: middle;' }&ensp;![uptime badge](https://uptime.rac3r4life.online/api/badge/169/uptime){ style='vertical-align: middle;' }&ensp;![firmware version badge](https://img.shields.io/badge/Firmware-v1.3.3.46-12A34C?logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDI0IDI0IiBmaWxsPSJub25lIiBzdHJva2U9IiMxMkEzNEMiIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIiBjbGFzcz0ibHVjaWRlIGx1Y2lkZS1jcHUgcHJldmlldy1pY29uIj48cGF0aCBkPSJNMTIgMjB2MiIvPjxwYXRoIGQ9Ik0xMiAydjIiLz48cGF0aCBkPSJNMTcgMjB2MiIvPjxwYXRoIGQ9Ik0xNyAydjIiLz48cGF0aCBkPSJNMiAxMmgyIi8+PHBhdGggZD0iTTIgMTdoMiIvPjxwYXRoIGQ9Ik0yIDdoMiIvPjxwYXRoIGQ9Ik0yMCAxMmgyIi8+PHBhdGggZD0iTTIwIDE3aDIiLz48cGF0aCBkPSJNMjAgN2gyIi8+PHBhdGggZD0iTTcgMjB2MiIvPjxwYXRoIGQ9Ik03IDJ2MiIvPjxyZWN0IHg9IjQiIHk9IjQiIHdpZHRoPSIxNiIgaGVpZ2h0PSIxNiIgcng9IjIiLz48cmVjdCB4PSI4IiB5PSI4IiB3aWR0aD0iOCIgaGVpZ2h0PSI4IiByeD0iMSIvPjwvc3ZnPgo=){ style='vertical-align: middle;' }

!!! links

    See more detailed information about the Creality K1C hardware...

    [More Kacey Info&ensp;:symbols-printer-3d-nozzle:](kacey_info.md){ .md-button }

**Hostname**

- `k1c-a71e`
{ .no-bullets }

**FQDN**

- `kacey.internal`
{ .no-bullets }

**OS / Firmware**

- [:brands-creality:&ensp;Creality FW](https://www.crealitycloud.com/downloads/firmware/flagship-series/k1c "Download Firmware Images"){ external-link }
{ .no-bullets }
- [:symbols-tux:&ensp;Buildroot](https://buildroot.org/){ external-link }
{ .no-bullets }
- [:services-klipper:&ensp;Klipper](https://www.klipper3d.org/Releases.html#klipper-0130){ external-link }
{ .no-bullets }

**Credentials**

- [:services-bitwarden:&ensp;Bitwarden](https://vault.bitwarden.com "Bitwarden Web Vault"){ external-link }
{ .no-bullets }
    - Local Network&ensp;:symbols-move-right:&ensp;"Fluidd (Creality K1C)"
    - Local Network&ensp;:symbols-move-right:&ensp;"root @ k1c-a71e"
    - SSH Keys&ensp;:symbols-move-right:&ensp;"Kacey (root)"

### :symbols-map-pin:&ensp;Location

- <!-- material/tags { include: [Office] } -->
{ .no-bullets }

## :symbols-network:&ensp;Network Configuration

| Interface | Status { data-sort-method="none" }                                                                               | IP Address { data-sort-method="dotsep" } | MAC Address         | Connected To                                                                                |
| :-------- | :--------------------------------------------------------------------------------------------------------------- | :--------------------------------------- | :------------------ | :------------------------------------------------------------------------------------------ |
| `wlan0`   | ![status badge](https://uptime.rac3r4life.online/api/badge/169/status?label=){ style='vertical-align: middle;' } | `192.168.50.15`                          | `FC:EE:28:09:A7:1E` | [:symbols-wifi-lock:&nbsp;Home](asus_rt-be92u.md#wi-fi-networks){ data-preview } _(VLAN50)_ |

| Interface | VLAN { data-sort-method="number" } | FQDN             | DNS Servers { data-sort-method="dotsep" } | Gateway { data-sort-method="dotsep" } |
| :-------- | :--------------------------------- | :--------------- | :---------------------------------------- | :------------------------------------ |
| `wlan0`   | :symbols-shield:&nbsp;VLAN50       | `kacey.internal` | `192.168.50.6` `192.168.50.2`             | `192.168.50.1`                        |

## :symbols-folder-tree:&ensp;Storage & Mounts

### :symbols-hard-drive:&ensp;Internal Drive

| Mount Point | Drive Type | Drive Capacity { data-sort-method="filesize" } | Device Path       | File System | Encryption |
| :---------- | :--------- | :--------------------------------------------- | :---------------- | :---------- | :--------- |
| `/usr/data` | eMMC       | 6.5 GB                                         | `/dev/mmcblk0p10` | `ext4`      | -          |
| `/overlay`  | eMMC       | 96.8 MB                                        | `/dev/mmcblk0p9`  | `ext4`      | -          |
| `/rom`      | ROM        | 126.8 MB                                       | `/dev/root`       | `squashfs`  | -          |

### :symbols-usb:&ensp;External / Attached

| Mount Point       | Drive Type      | Drive Capacity { data-sort-method="filesize" } | Device Path | File System | Encryption |
| :---------------- | :-------------- | :--------------------------------------------- | :---------- | :---------- | :--------- |
| `/tmp/udisk/sda1` | USB Flash Drive | 14.5 GB                                        | `/dev/sda1` | `vfat`      | -          |

## :symbols-cloud:&ensp;Services & Containers

### :symbols-tux:&ensp;Native Linux

| Service                                                     | Port(s) { data-sort-method="number" } | Status { data-sort-method="none" }                                                                                   | Role / Notes { data-sort-method="none" }                                           |
| :---------------------------------------------------------- | :-----------------------------------: | :------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------- |
| [:services-fluidd:&nbsp;Fluidd](../03_services/fluidd.md)   |            `80`<br>`4408`             | ![Fluidd status](https://uptime.rac3r4life.online/api/badge/175/status?label=){ style='vertical-align: middle;' }    | A free and open-source Klipper web interface for managing your 3D-printer.         |
| [:symbols-api:&nbsp;Moonraker](../03_services/moonraker.md) |                `7125`                 | ![Moonraker status](https://uptime.rac3r4life.online/api/badge/174/status?label=){ style='vertical-align: middle;' } | Web API server for [Klipper](https://www.klipper3d.org/){ external-link }.         |
| [:symbols-square-terminal:&nbsp;SSH](../03_services/ssh.md) |                 `22`                  | ![SSH status](https://uptime.rac3r4life.online/api/badge/173/status?label=){ style='vertical-align: middle;' }       | Secure encrypted communication between two trusted hosts over an insecure network. |

---

## :symbols-sticky-notes:&ensp;Maintenance & Notes

??? config "Modifications"

    :symbols-cpu:&ensp;**Firmware**

    :    The standard firmware from Creality is heavily modified with the [Creality Helper Script](https://guilouz.github.io/Creality-Helper-Script-Wiki/){ external-link }.  See documentation for configuration issues.

    :symbols-package:&ensp;**Software**

    :   Fluidd

        - For information regarding the [Fluidd](../03_services/fluidd.md) Web UI see the [documentation](https://docs.fluidd.xyz/ "Fluidd Docs"){ external-link }.  

    :   Klipper / Moonraker

        - For information regarding Klipper configuration see the [documentation](https://www.klipper3d.org/ "Klipper Docs"){ external-link }.
        - Moonraker is an API that allows Fluidd to communicate with Klipper. See Moonraker [documentation](https://moonraker.readthedocs.io/en/latest/ "Moonraker Docs"){ external-link }.

    :   HelixScreen

        - HelixScreen is a replacement UI for the printer's LCD touchscreen that can control many more functions of the 3D-printer. It integrates with the Moonraker API for its functions.
        - For more information about HelixScreen and help with configuration see the [documentation](https://helixscreen.org/installation/ "HelixScreen Docs"){ external-link }.

    :symbols-wrench:&ensp;**Hardware**

    :   [Bed Leveling Knobs](../3d_printing/k1_bed_level_knobs.md)

        - Changes from a fixed bed to an adjustable bed with aluminum knobs.

    :   [PROWIPER^&copy;^ Mod](../3d_printing/prowiper_mod.md)

        - Replaces the standard nozzle wiping brush at the back of the build plate.

    :   [Bento Box v2.1](../3d_printing/bento_box.md)

        - Adds a HEPA & activated carbon based air scrubber for the chamber; reducing harmful PM2.5 particulate matter and VOCs emitted during prints. The air scrubber uses two 5015 blower fans connected with a splitter to the spare 2-pin, 24V fan header on the printer's motherboard.

### :symbols-rotate-cw-clock:&ensp;Update Process

Update most software through the [Fluidd Web UI](http://kacey.internal){ external-link }. Update Entware packages in terminal via [SSH](../03_services/ssh.md). Update firmware manually with downloaded `*.img` file on a `FAT32` formatted USB stick. See [Force Downgrade Firmware](#downgrade-firmware) for information about rolling back to an older firmware version after a bad update.

### :symbols-cloud-upload:&ensp;Backup Policy

Configuration files are backed up automatically to a private [GitHub](https://github.com/benhaube/creality-K1C-klipper-backup){ external-link } repository, `creality-K1C-klipper-backup`. After every factory reset and reinstall of the git backup utility you cannot continue backing up to the same repository. Instead of creating a new repository we create a new branch in the same repository named by the date of the factory reset. The current default branch is `reset-09-13`.

In addition to the git repository backup we use the printer's built-in backup scripts to create `.tar.gz` archives of the Klipper configuration files and the Moonraker database. These archives are stored on the [ZimaOS NAS](zimaos_nas.md) in the `/media/Quick-Storage/Backup/k1c-a71e` directory, and they can be restored using the same built-in backup scripts. This is the recommended way to get the printer restored after a factory reset because it faster and more comprehensive.

### :symbols-calendar-clock:&ensp;Change Date & Time { #change-date-time }

In some cases date and time are not correct and defined by default to `Sun Mar 1 13:29:37 CET 2020`. This guide explains how to set the correct date and time on your printer based on your time zone. This procedure must be repeated after restoring the printer to factory settings or if you update the firmware.

1.  Connect to printer via [SSH](../03_services/ssh.md).
2.  Enter this command to see the current date and time defined on your printer:

    ``` bash
    date
    ```

    - If date and time are correct, there is no need to continue.

3.  Enter this command to see the current time zone defined on your printer:

    ``` bash
    ls -l /etc/localtime | awk '{print $6, $7, $8, $9, $10, $11}'
    ```

    ``` shell-session title="Example Output"
    Jan 10 16:04 /etc/localtime -> ../usr/share/zoneinfo/America/New_York
    ```

4.  Enter this command to delete the current time zone:

    ``` bash
    rm -rf /etc/localtime
    ```

5.  Enter this command to display the list of available zones:

    ``` bash
    ls /usr/share/zoneinfo | grep '^[A-Z]'
    ```

6.  Enter this command to display the list of cities available in the chosen zone (by replacing the `XXX` with the zone):

    ``` bash
    ls /usr/share/zoneinfo/XXX | grep '^[A-Z]'
    ```

7.  When you have find your current time zone, enter this command to define it (by replacing the `XXX` with the zone and `YYY` by the city):

    ``` bash
    ln -s /usr/share/zoneinfo/XXX/YYY /etc/localtime
    ```

8.  Enter this command to restart NTP server to take effect:

    ``` bash
    /etc/init.d/S49ntp restart
    ```

9.  Then enter this command again to see the changes applied:

    ``` bash
    date
    ```

### :symbols-cpu:&ensp;Downgrade Firmware

![firmware version badge](https://img.shields.io/badge/Firmware-v1.3.3.46-12A34C){ style='vertical-align: middle;' }

If you updated your **K1 / K1C / K1 Max** and can’t downgrade because the printer says “version is new” or fails via UI, follow these steps to bypass the security check.

[Creality Firmware&ensp;:brands-creality:](https://www.crealitycloud.com/downloads/firmware/flagship-series/k1c){ .md-button }

#### Prerequisites

1. `FAT32` USB drive with the desired firmware `*.img` file.
2. [SSH](../03_services/ssh.md) access enabled.

#### Step-by-Step

1.  Clear modifications and enable Write access:

    ``` bash
    rm -rf /overlay/upper/*
    mount -o remount,rw /
    ```

2.  Create a “hacked” update script: _(We copy the original to the `/tmp` directory and bypass the version check)_

    ``` bash
    cp /etc/ota_bin/local_ota_update.sh /tmp/local_ota_update_forced.sh
    sed -i 's/exit 1/echo "Ignoring lock..."/g' /tmp/local_ota_update_forced.sh
    chmod +x /tmp/local_ota_update_forced.sh
    ```

3.  Run the forced downgrade: _(Make sure the `*.img` filename matches the one on your USB drive)_

    ``` bash
    /tmp/local_ota_update_forced.sh /tmp/udisk/sda1/YOUR_FILE_NAME_HERE.img
    ```

4.  **Wait:** Once you see `ota: stopped success`, the printer will reboot into the downgraded firmware.

### :symbols-file-terminal:&ensp;Creality Helper Script

![release badge](https://img.shields.io/github/v/tag/Guilouz/Creality-Helper-Script?sort=semver&label=Helper-Script){ style='vertical-align: middle;' }

The Helper Script allows you to install the latest official builds and many useful features. It is completely automated and necessary changes are made automatically when installing a feature and restored after uninstallation. When the script is updated, installed files are automatically updated as well.

[Helper-Script&ensp;:brands-github:](https://github.com/Guilouz/Creality-Helper-Script){ .md-button }

!!! warning

    FOR ^^K1 SERIES^^:&ensp;ONLY USE THIS SCRIPT WITH FIRMWARE `1.3.3.5` AND ABOVE!<br>
    FOR ^^KE SERIES^^:&ensp;ONLY USE THIS SCRIPT WITH FIRMWARE `1.1.0.12` AND ABOVE!<br>
    FOR ^^ENDER-3 V3 SERIES^^:&ensp;ONLY USE THIS SCRIPT WITH FIRMWARE `1.2.1.3` AND ABOVE!

    ---

    Please restore firmware to **factory settings** before using script to avoid issue.

#### Installation

If you have already installed **Moonraker**, **Fluidd** or **Mainsail** provided by Creality, please uninstall them first using `[Remove]` Menu.

1.  Connect to printer via [SSH](../03_services/ssh.md).
2.  Enter the following command to install script in `/usr/data` folder:

    ``` bash
    git clone --depth 1 https://github.com/Guilouz/Creality-Helper-Script.git /usr/data/helper-script
    ```

3.  Enter this command to run the script:

    ``` bash
    sh /usr/data/helper-script/helper.sh
    ```

4.  If you encounter an issue to clone Helper Script repository, enter this command before cloning:

    ``` bash
    git config --global http.sslVerify false
    ```

5.  Also, make sure your system date and time are correct. See [Change Date & Time](#change-date-time) section.

#### Installed Software

![Creality Helper Script "Information" menu CLI output](../assets/screenshots/helper-script-info-menu-light.png#only-light){ .on-glb align=right width=550 }
![Creality Helper Script "Information" menu CLI output](../assets/screenshots/helper-script-info-menu-dark.png#only-dark){ .on-glb align=right width=550 }

1.  Essentials:
    - Moonraker & Nginx
    { .no-bullets }
    - Fluidd
    { .no-bullets }
2.  Utilities:
    - Entware
    { .no-bullets }
    - Klipper Gcode Shell Command
    { .no-bullets }
3. Improvements:
    - Klipper Adaptive Meshing & Purging
    { .no-bullets }
    - Nozzle Cleaning Fan Control
    { .no-bullets }
    - Fans Control Macros
    { .no-bullets }
    - Improved Shapers Calibrations
    { .no-bullets }
    - Useful Macros
    { .no-bullets }
    - Save Z-Offset Macros
    { .no-bullets } 
    - Screws Tilt Adjust Support
    { .no-bullets }
    - M600 Support
    { .no-bullets }
    - Git Backup
    { .no-bullets }
4. Camera:
    - Moonraker Timelapse
    { .no-bullets }
5. Remote Access:
    - Mobileraker Companion
    { .no-bullets }
6. Customization:
    - Remove Creality Web Interface
    { .no-bullets }
    - Creality Dynamic Logos for Fluidd
    { .no-bullets }

### :symbols-app-window:&ensp;HelixScreen

![release badge](https://img.shields.io/github/v/release/prestonbrown/helixscreen?label=HelixScreen&color=%23C61434){ style="vertical-align: middle;" }

Your printer can do way more than your current touchscreen lets you. Bed mesh visualization, input shaper graphs, multi-material management, print history — it's all trapped in a browser tab. HelixScreen puts it at your fingertips. Fast, beautiful, and frugal enough to run on hardware you already own — your printer's onboard SoC, a Raspberry Pi from a drawer, or anything newer.

[HelixScreen&ensp;:brands-github:](https://github.com/prestonbrown/helixscreen){ .md-button }

!!! tip

    Installing HelixScreen stops the stock Creality UI, and with it the backend **Creality Print** and the **Creality Cloud** app use — so those can no longer reach the printer. Fluidd, Mainsail, Moonraker uploads and HelixScreen’s own file browser are unaffected.

    Installs to `/usr/data/helixscreen/`, boot service at `/etc/init.d/S99helixscreen`.

![Screenshot of HelixScreen home screen UI](../assets/screenshots/helixscreen-home.png){ .on-glb align=right width=400 }

#### One-Step Install

If your K1 has internet access, install directly on the printer:

1. Connect to printer via [SSH](../03_services/ssh.md).
2. Enter the following command to download and run the `install.sh` script:

    ``` bash
    wget -O - http://dl.helixscreen.org/install.sh | sh
    ```

#### Two-Step Install

If your printer doesn’t have internet access, download on another computer first:

1. Go to the [latest release](https://github.com/prestonbrown/helixscreen/releases/latest) page and download:
    - `helixscreen-k1.zip` _(the K1 release archive)_
    - `install.sh` _(the installer script, under “Assets”)_
2. Or use the command line _(replace `vX.Y.Z` with the actual version)_:

    ``` bash
    VERSION=vX.Y.Z  # Check latest at https://github.com/prestonbrown/helixscreen/releases/latest
    wget "https://github.com/prestonbrown/helixscreen/releases/download/${VERSION}/helixscreen-k1.zip"
    wget https://raw.githubusercontent.com/prestonbrown/helixscreen/main/scripts/install.sh
    ```

3. Copy to your printer and install:

    ``` bash
    scp helixscreen-k1.zip install.sh root@<printer-ip>:/usr/data/
    ssh root@<printer-ip>
    sh /usr/data/install.sh --local /usr/data/helixscreen-k1.zip
    ```
