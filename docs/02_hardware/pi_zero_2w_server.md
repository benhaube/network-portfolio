---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: symbols/server
title: Pi Zero 2W Server
subtitle: Reverse-Proxy Server
description: A tiny, low-power server acting as a dedicated as Caddy reverse-proxy, giving unique '.internal' FQDNs to services hosted on the LAN.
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

![Lucide 'server' icon](../assets/icons/pi-zero.svg){ width=200 }

# Pi Zero 2W Server

_Reverse-Proxy Server_

[Raspberry Pi Docs&ensp;:brands-raspberry-pi:](https://www.raspberrypi.com/documentation/computers/zero.html#zero2w){ .md-button .md-button--primary }&emsp;[Debian Docs&ensp;:brands-debian:](https://www.debian.org/doc/){ .md-button .md-button--primary }&emsp;[Datasheet&ensp;:symbols-file-chart-column:](../assets/manuals/pi-zero-2-w-product-brief.pdf){ .md-button .md-button--primary }

---

![Raspberry Pi Zero 2W — Single Board Computer](../assets/images/ras-pi-zero-2w.png){ width=400 align=right .no-shadow }

## :symbols-info:&ensp;Device Overview

A tiny, low-power server acting as a dedicated as Caddy reverse-proxy, giving unique `.internal` FQDNs to services hosted on the local network. Located on the stationary printer cart in the office upstairs, and connected to the local network via 2.4 GHz Wi-Fi _(SSID: `Home`)_.

![status badge](https://uptime.rac3r4life.online/api/badge/121/status){ style='vertical-align: middle;' }&ensp;![uptime badge](https://uptime.rac3r4life.online/api/badge/121/uptime){ style='vertical-align: middle;' }&ensp;![debian version badge](https://img.shields.io/debian/v/debian-history/stable?logo=debian&logoColor=A80030&label=Debian%20Linux&color=A80030){ style='vertical-align: middle;' }

**Hostname**

- `pi-zero`
{ .no-bullets }

**FQDN**

- `pi-zero.internal`
{ .no-bullets }

**OS / Firmware**

- [:brands-debian:&ensp;Debian Linux](https://www.debian.org/distrib/ "Download Debian"){ external-link }
{ .no-bullets }

**Credentials**

-   [:services-bitwarden:&ensp;Bitwarden](https://vault.bitwarden.com "Bitwarden Web Vault"){ external-link }
{ .no-bullets }
    - Local Network&ensp;:symbols-move-right:&ensp;"admin @ pi-zero"
    - SSH keys&ensp;:symbols-move-right:&ensp;"Pi Zero Server"

### :symbols-map-pin:&ensp;Location

- <!-- material/tags { include: [Office, Printer Cart] } -->
{ .no-bullets }

### :symbols-circuit-board:&ensp;Core Specs

| CPU                                  | Cores / Threads        | CPU Freq. | RAM          | GPU          | GPU Freq. | VRAM     |
| :----------------------------------- | :--------------------- | :-------- | :----------- | :----------- | :-------- | :------- |
| :brands-arm:&nbsp;BCM2837 _(Armv-8)_ | 4C / 4T _(Cortex-A53)_ | 1.2 GHz   | 512 MB SDRAM | VideoCore IV | 400 MHz   | _Shared_ |

## :symbols-network:&ensp;Network Configuration

| Interface | Status { data-sort-method="none" }                                                                               | IP Address { data-sort-method="dotsep" } | MAC Address         | Connected To                                                                                |
| :-------- | :--------------------------------------------------------------------------------------------------------------- | :--------------------------------------- | :------------------ | :------------------------------------------------------------------------------------------ |
| `wlan0`   | ![wlan0 status](https://uptime.rac3r4life.online/api/badge/121/status?label=){ style='vertical-align: middle;' } | `192.168.50.3`                           | `2c:cf:67:db:f5:e2` | [:symbols-wifi-lock:&nbsp;Home](asus_rt-be92u.md#wi-fi-networks){ data-preview } _(VLAN50)_ |

| Interface | VLAN { data-sort-method="number" } | FQDN               | DNS Servers { data-sort-method="dotsep" } | Gateway { data-sort-method="dotsep" } |
| :-------- | :--------------------------------: | :----------------- | :---------------------------------------- | :------------------------------------ |
| `wlan0`   |    :symbols-shield:&nbsp;VLAN50    | `pi-zero.internal` | `192.168.50.6` `192.168.50.2`             | `192.168.50.1`                        |

## :symbols-folder-tree:&ensp;Storage & Mounts

### :symbols-hard-drive:&ensp;Internal Drive(s)

| Mount Point      | Drive Type | Drive Capacity { data-sort-method="filesize" } | Device Path      | File System | Encryption |
| :--------------- | :--------- | :--------------------------------------------- | :--------------- | :---------- | :--------- |
| `/`              | MicroSD    | 29 GB                                          | `/dev/mmcblk0p2` | `ext4`      | -          |
| `/boot/firmware` | MicroSD    | 512 MB                                         | `/dev/mmcblk0p1` | `vfat`      | -          |
| `/var/log`       | RAM        | 80 MB                                          | `log2ram`        | `tmpfs`     | -          |

## :symbols-cloud:&ensp;Services & Containers

### :symbols-tux:&ensp;Native Linux

| Service                                                                | Port(s) { data-sort-method="number" } | Status { data-sort-method="none" }                                                                                  | Role / Notes { data-sort-method="none" }                                                             |
| :--------------------------------------------------------------------- | :-----------------------------------: | :------------------------------------------------------------------------------------------------------------------ | :--------------------------------------------------------------------------------------------------- |
| [:services-beszel:&nbsp;Beszel Agent](../03_services/beszel.md)        |                `45876`                | ![Beszel status](https://uptime.rac3r4life.online/api/badge/72/status?label=){ style='vertical-align: middle;' }    | Agent for Beszel Hub *(hosted on [Pi 4B Server](pi_4b_server.md#docker-container){ data-preview })*. |
| [:services-caddy:&nbsp;Caddy](../03_services/caddy.md)                 |             `80`<br>`443`             | ![Caddy status](https://uptime.rac3r4life.online/api/badge/105/status?label=){ style='vertical-align: middle;' }    | Used as a _reverse-proxy_ for creating unique domains for locally hosted services.                   |
| [:services-glances:&nbsp;Glances](../03_services/glances.md)           |                `61208`                | ![status badge](https://uptime.rac3r4life.online/api/badge/203/status?label=){ style='vertical-align: middle;' }    | A `top` / `htop` alternative for GNU / Linux, BSD, Mac OS and Windows operating systems.             |
| [:symbols-square-terminal:&nbsp;SSH](../03_services/ssh.md)            |                 `22`                  | ![SSH status](https://uptime.rac3r4life.online/api/badge/16/status?label=){ style='vertical-align: middle;' }       | Secure encrypted communication between two trusted hosts over an insecure network.                   |
| [:services-syncthing-alt:&nbsp;Syncthing](../03_services/syncthing.md) |     `8384`<br>`22000`<br>`21027`      | ![Syncthing status](https://uptime.rac3r4life.online/api/badge/28/status?label=){ style='vertical-align: middle;' } | Open decentralized file synchronization.                                                             |

### :symbols-container:&ensp;Docker Container

| Service                                                             | Port(s) { data-sort-method="number" } | Status { data-sort-method="none" }                                                                                      | Role / Notes { data-sort-method="none" }                                                    |
| :------------------------------------------------------------------ | :-----------------------------------: | :---------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------ |
| [:brands-docker:&nbsp;Docker Proxy](../03_services/docker-proxy.md) |                `2375`                 | ![Docker Proxy status](https://uptime.rac3r4life.online/api/badge/185/status?label=){ style='vertical-align: middle;' } | Proxy over your Docker socket to restrict which requests it accepts.                        |
| [:services-dockge:&nbsp;Dockge](../03_services/dockge.md)           |                `5001`                 | ![Dockge status](https://uptime.rac3r4life.online/api/badge/58/status?label=){ style='vertical-align: middle;' }        | A fancy, easy-to-use and reactive self-hosted Docker `compose.yaml` stack-oriented manager. |

---

## :symbols-sticky-notes:&ensp;Maintenance & Notes

--8<-- "maintenance-raspi.md"

### :symbols-log-in:&ensp;Fastfetch Login Preset

![Fastfetch login preset on Debian Server](../assets/screenshots/fastfetch-pi-zero-light.png#only-light){ .on-glb width=340 align=right }
![Fastfetch login preset on Debian Server](../assets/screenshots/fastfetch-pi-zero-dark.png#only-dark){ .on-glb width=340 align=right }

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
