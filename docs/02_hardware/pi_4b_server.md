---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: symbols/server
title: Pi 4B Server
subtitle: Secondary DNS Server
description: The secondary DNS server in the Technitium cluster, a CUPS print server, a Home Assistant server, and host for other Docker containers.
tags:
  - Container Host
  - DNS
  - Hardware
  - Infrastructure
  - Linux
  - Network
  - Office 
  - Printer Cart
  - Server
hide:
  - toc
---

![Lucide 'server' icon](../assets/icons/pi-server.svg){ width=200 }

# Pi 4B Server

_Secondary DNS Server_

[Raspberry Pi Docs&ensp;:brands-raspberry-pi:](https://www.raspberrypi.com/documentation/computers/sbcs.html#rpi4b){ .md-button .md-button--primary }&emsp;[Debian Docs&ensp;:brands-debian:](https://www.debian.org/doc/){ .md-button .md-button--primary }&emsp;[Datasheet&ensp;:symbols-file-chart-column:](../assets/manuals/pi-4-datasheet.pdf){ .md-button .md-button--primary }

---

![Raspberry Pi 4B — Single Board Computer](../assets/images/ras-pi-4b.png){ width=400 align=right .no-shadow }

## :symbols-info:&ensp;Device Overview

The secondary DNS server in the [Technitium](../03_services/technitium.md#overview){ data-preview } cluster, a CUPS print server, a Home Assistant server, and host for other [Docker](https://www.docker.com/){ external-link } containers. Located next to the Ai-Mesh node on the stationary printer cart in the office upstairs, and connected to the local network through the [TP-Link Switch](tp-link_switch.md#physical-overview){ data-preview }.

![status badge](https://uptime.rac3r4life.online/api/badge/132/status){ style='vertical-align: middle;' }&ensp;![uptime badge](https://uptime.rac3r4life.online/api/badge/132/uptime){ style='vertical-align: middle;' }&ensp;![debian version badge](https://img.shields.io/debian/v/debian-history/stable?logo=debian&logoColor=A80030&label=Debian%20Linux&color=A80030){ style='vertical-align: middle;' }

**Hostname**

- `pi-server` _(VLAN50 / `eth0`)_
{ .no-bullets }
- `home-assistant` _(VLAN53 / `wlan0`)_
{ .no-bullets }

**FQDN**

- `pi-server.internal`
{ .no-bullets }

**OS / Firmware**

- [:brands-debian:&ensp;Debian Linux](https://www.debian.org/distrib/ "Download Debian"){ external-link }
{ .no-bullets }

**Credentials**

-   [:services-bitwarden:&ensp;Bitwarden](https://vault.bitwarden.com "Bitwarden Web Vault"){ external-link }
{ .no-bullets }
    - Local Network&ensp;:symbols-move-right:&ensp;"admin @ pi-server"
    - SSH keys&ensp;:symbols-move-right:&ensp;"Pi 4B Server"

### :symbols-map-pin:&ensp;Location

- <!-- material/tags { include: [Office, Printer Cart] } -->
{ .no-bullets }

### :symbols-circuit-board:&ensp;Core Specs

| CPU                                   | Cores / Threads        | CPU Freq. | RAM                       | GPU             | GPU Freq. | VRAM     |
| :------------------------------------ | :--------------------- | :-------- | :------------------------ | :-------------- | :-------- | :------- |
| :brands-arm:&nbsp;BCM2711 _(Armv8-A)_ | 4C / 4T _(Cortex-A72)_ | 1.5 GHz   | 4 GB LPDDR4 _(2400 MT/s)_ | VideoCore VI 3D | 500 MHz   | _Shared_ |

## :symbols-network:&ensp;Network Configuration

| Interface | Status { data-sort-method="none" }                                                                               | IP Address { data-sort-method="dotsep" } | MAC Address         | Connected To                                                                                                 |
| :-------- | :--------------------------------------------------------------------------------------------------------------- | :--------------------------------------- | :------------------ | :----------------------------------------------------------------------------------------------------------- |
| `eth0`    | ![eth0 status](https://uptime.rac3r4life.online/api/badge/120/status?label=){ style='vertical-align: middle;' }  | `192.168.50.2`                           | `E4:5F:01:A4:60:07` | [:symbols-ethernet-port:&nbsp;TP-Link Switch](tp-link_switch.md#port-map){ data-preview } _(port 3, VLAN50)_ |
| `wlan0`   | ![wlan0 status](https://uptime.rac3r4life.online/api/badge/131/status?label=){ style='vertical-align: middle;' } | `192.168.53.2`                           | `E4:5F:01:A4:60:08` | [:symbols-wifi-lock:&nbsp;2G_IoT](asus_rt-be92u.md#wi-fi-networks){ data-preview } _(VLAN53)_                |

| Interface | VLAN { data-sort-method="number" } | FQDN                 | DNS Servers { data-sort-method="dotsep" } | Gateway { data-sort-method="dotsep" } |
| :-------- | :--------------------------------- | :------------------- | :---------------------------------------- | :------------------------------------ |
| `eth0`    | :symbols-shield:&nbsp;VLAN50       | `pi-server.internal` | `127.0.0.1`                               | `192.168.50.1`                        |
| `wlan0`   | :symbols-shield-house:&nbsp;VLAN53 | `-`                  | `127.0.0.1`                               | `192.168.53.1`                        |

## :symbols-folder-tree:&ensp;Storage & Mounts

### :symbols-hard-drive:&ensp;Internal Drive(s)

| Mount Point      | Drive Type | Drive Capacity { data-sort-method="filesize" } | Device Path      | File System | Encryption |
| :--------------- | :--------- | :--------------------------------------------- | :--------------- | :---------- | :--------- |
| `/`              | MicroSD    | 117 GB                                         | `/dev/mmcblk0p2` | `ext4`      | -          |
| `/boot/firmware` | MicroSD    | 512 MB                                         | `/dev/mmcblk0p1` | `vfat`      | -          |
| `/var/log`       | RAM        | 128 MB                                         | `log2ram`        | `tmpfs`     | -          |

### :symbols-usb:&ensp;External / Attached

| Mount Point      | Drive Type      | Drive Capacity { data-sort-method="filesize" } | Device Path | File System | Encryption |
| :--------------- | :-------------- | :--------------------------------------------- | :---------- | :---------- | :--------- |
| `/mnt/usb-drive` | USB Flash Drive | 28.7 GB                                        | `/dev/sda1` | `ext4`      | -          |

## :symbols-cloud:&ensp;Services & Containers

### :symbols-tux:&ensp;Native Linux

| Service                                                                | Port(s) { data-sort-method="number" } | Status { data-sort-method="none" }                                                                                  | Role / Notes { data-sort-method="none" }                                           |
| :--------------------------------------------------------------------- | :-----------------------------------: | :------------------------------------------------------------------------------------------------------------------ | :--------------------------------------------------------------------------------- |
| [:symbols-printer:&nbsp;CUPS](../03_services/cups_print_server.md)     |                 `631`                 | ![CUPS status](https://uptime.rac3r4life.online/api/badge/101/status?label=){ style='vertical-align: middle;' }     | A standards-based, open-source printing system.                                    |
| [:symbols-square-terminal:&nbsp;SSH](../03_services/ssh.md)            |                 `22`                  | ![SSH status](https://uptime.rac3r4life.online/api/badge/15/status?label=){ style='vertical-align: middle;' }       | Secure encrypted communication between two trusted hosts over an insecure network. |
| [:symbols-folder-tree:&nbsp;SMB](../03_services/smb.md)                |                 `445`                 | ![SMB status](https://uptime.rac3r4life.online/api/badge/108/status?label=){ style='vertical-align: middle;' }      | Remote file system access.                                                         |
| [:services-syncthing-alt:&nbsp;Syncthing](../03_services/syncthing.md) |     `8384`<br>`22000`<br>`21027`      | ![Syncthing status](https://uptime.rac3r4life.online/api/badge/27/status?label=){ style='vertical-align: middle;' } | Open decentralized file synchronization.                                           |
| [:services-technitium:&nbsp;Technitium](../03_services/technitium.md)  |        `53`<br>`443`<br>`5380`        | ![Chrony status](https://uptime.rac3r4life.online/api/badge/38/status?label=){ style='vertical-align: middle;' }    | An open-source authoritative as well as recursive DNS server.                      |

### :symbols-container:&ensp;Docker Container

| Service                                                                            | Port(s) { data-sort-method="number" } | Status { data-sort-method="none" }                                                                                         | Role / Notes { data-sort-method="none" }                                                                  |
| :--------------------------------------------------------------------------------- | :-----------------------------------: | :------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------- |
| [:services-arcane:&nbsp;Arcane Agent](../03_services/arcane.md)                    |                `3553`                 | ![Authentik status](https://uptime.rac3r4life.online/api/badge/181/status?label=){ style='vertical-align: middle;' }       | Modern Docker management, designed for everyone.                                                          |
| [:services-beszel:&nbsp;Beszel Hub](../03_services/beszel.md)                      |           `8090`<br>`45876`           | ![Beszel status](https://uptime.rac3r4life.online/api/badge/31/status?label=){ style='vertical-align: middle;' }           | A lightweight server monitoring hub with historical data, docker stats, and alerts.                       |
| [:services-cloudflare-zero-trust:&nbsp;Cloudflared](../03_services/cloudflared.md) |                `60123`                | ![Cloudflared status](https://uptime.rac3r4life.online/api/badge/64/status?label=){ style='vertical-align: middle;' }      | Secure reverse-proxy tunnel for hosting private services on the public internet.                          |
| [:brands-docker:&nbsp;Docker Proxy](../03_services/docker-proxy.md)                |                `2375`                 | ![Docker Proxy status](https://uptime.rac3r4life.online/api/badge/178/status?label=){ style='vertical-align: middle;' }    | Proxy over your Docker socket to restrict which requests it accepts.                                      |
| [:services-dockge:&nbsp;Dockge](../03_services/dockge.md)                          |                `5001`                 | ![Dockge status](https://uptime.rac3r4life.online/api/badge/51/status?label=){ style='vertical-align: middle;' }           | A fancy, easy-to-use and reactive self-hosted Docker `compose.yaml` stack-oriented manager.               |
| [:services-glance:&nbsp;Glance (Stack)](../03_services/glance.md)                  |      `8580`<br>`4463`<br>`9090`       | ![Glance status](https://uptime.rac3r4life.online/api/badge/48/status?label=){ style='vertical-align: middle;' }           | A self-hosted dashboard that puts all your feeds in one place.                                            |
| [:services-glances:&nbsp;Glances](../03_services/glances.md)                       |                `61208`                | ![Glances status](https://uptime.rac3r4life.online/api/badge/45/status?label=){ style='vertical-align: middle;' }          | A `top` / `htop` alternative for GNU / Linux, BSD, Mac OS and Windows operating systems.                  |
| [:services-globalping:&nbsp;Globalping Probe](../03_services/globalping-probe.md)  |                  `-`                  | ![Globalping Probe status](https://uptime.rac3r4life.online/api/badge/79/status?label=){ style='vertical-align: middle;' } | A global network of probes to run network tests like ping, traceroute and DNS resolve.                    |
| [:services-home-assistant:&nbsp;Home Assistant](../03_services/home_assistant.md)  |                `8123`                 | ![Home Assistant status](https://uptime.rac3r4life.online/api/badge/8/status?label=){ style='vertical-align: middle;' }    | Open-source home automation that puts local control and privacy first.                                    |
| [:services-it-tools:&nbsp;IT-Tools](../03_services/it-tools.md)                    |           `8000`<br>`8080`            | ![IT-Tools status](https://uptime.rac3r4life.online/api/badge/164/status?label=){ style='vertical-align: middle;' }        | Collection of handy online tools for developers, with great UX.                                           |
| [:brands-matter:&nbsp;Matter Server](../03_services/matter_server.md)              |                `5580`                 | ![Matter status](https://uptime.rac3r4life.online/api/badge/86/status?label=){ style='vertical-align: middle;' }           | Serves as the foundation to provide Matter support to [Home Assistant](../03_services/home_assistant.md). |
| [:services-portracker:&nbsp;Portracker](../03_services/portracker.md)              |                `4999`                 | ![Portracker status](https://uptime.rac3r4life.online/api/badge/41/status?label=){ style='vertical-align: middle;' }       | A self-hosted, real-time port monitoring and discovery tool.                                              |
| [:services-uptime-kuma:&nbsp;Uptime Kuma](../03_services/uptime_kuma.md)           |                `3001`                 | ![Uptime Kuma status](https://uptime.rac3r4life.online/api/badge/111/status?label=){ style='vertical-align: middle;' }     | A fancy self-hosted monitoring tool.                                                                      |

---

## :symbols-sticky-notes:&ensp;Maintenance & Notes

--8<-- "maintenance-raspi.md"

### :symbols-log-in:&ensp;Fastfetch Login Preset

![Fastfetch login preset on Debian Server](../assets/screenshots/fastfetch-pi-server-light.png#only-light){ .on-glb width=340 align=right }
![Fastfetch login preset on Debian Server](../assets/screenshots/fastfetch-pi-server-dark.png#only-dark){ .on-glb width=340 align=right }

![fastfetch release badge](https://img.shields.io/github/v/tag/fastfetch-cli/fastfetch?sort=semver&label=Fastfetch&color=0172B1){ style="vertical-align: middle;" }&ensp;![login preset release badge](https://img.shields.io/github/v/tag/benhaube/fastfetch-login-preset?sort=semver&label=Login%20Preset&color=0172B1){ style="vertical-align: middle;" }

The Fastfetch Login Preset prints a customized Fastfetch output that shows relevant information every time a new terminal session is started. All variants of the preset are hosted in a code repository on GitHub.

[Fastfetch&ensp;:brands-github:](https://github.com/fastfetch-cli/fastfetch){ .md-button }&emsp;[Login Preset&ensp;:brands-github:](https://github.com/benhaube/fastfetch-login-preset){ .md-button }

#### Install & Configure

1.  Install the JSON parsing library dependency:

    ``` bash 
    sudo apt update
    sudo apt install libyyjson0
    ```

2.  Download the `fastfetch-install.sh` script from my [GitHub](https://github.com/benhaube/fastfetch-login-preset){ external-link } repository:

    ``` bash 
    curl -fsSLO https://raw.githubusercontent.com/benhaube/fastfetch-login-preset/refs/heads/master/fastfetch-install.sh
    ```

3.  Move the install script into the `/opt/scripts` directory, and give it permission to execute:

    ``` bash
    sudo mv fastfetch-install.sh /opt/scripts && sudo chown root:root /opt/scripts/fastfetch-install.sh && sudo chmod 755 /opt/scripts/fastfetch-install.sh
    ```

4.  Run the `fastfetch-install.sh` shell script to install the latest version of fastfetch into the `/usr/bin` directory:

    ``` bash
    sudo ./opt/scripts/fastfetch-install.sh --dir /usr
    ```

5.  Copy the `login.jsonc` preset file into the presets directory:

    ``` bash 
    sudo cp login.jsonc /usr/share/fastfetch/presets
    ```

6.  Add the `fastfetch` command to the `~/.bashrc` file:

    ``` bash 
    echo "" && fastfetch -c login  # (1)!
    ```

    1. The `#!bash echo ""` command inserts a blank line above the Fastfetch printout. The symbols `&&` tell Bash to run the first command then the second command in order.

#### Auto Update

1.  Create the Systemd service unit file:

    ``` bash
    sudo nano /etc/systemd/system/fastfetch-update.service
    ```

    ``` systemd { .mono-title title="/etc/systemd/system/fastfetch-update.service" }
    [Unit]
    Description=Weekly Fastfetch update script

    [Service]
    Type=oneshot
    ExecStart=/opt/scripts/fastfetch-install.sh --dir /usr

    [Install]
    WantedBy=multi-user.target
    ```

2.  Create the Systemd timer unit file:

    ``` bash
    sudo nano /etc/systemd/system/fastfetch-update.timer
    ```

    ``` systemd { .mono-title title="/etc/systemd/system/fastfetch-update.timer" }
    [Unit]
    Description=Run weekly Fastfetch update script

    [Timer]
    OnCalendar=Sun 06:00:00
    Persistent=true
    RandomizedDelaySec=5m

    [Install]
    WantedBy=timers.target
    ```

3.  Reload Systemd daemons and enable timer unit:

    ``` bash
    sudo systemctl daemon-reload
    sudo systemctl enable --now fastfetch-update.timer
    ```
