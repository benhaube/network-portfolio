---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: symbols/server-nas
title: ZimaOS NAS
subtitle: Rack-Mount ZimaBoard 2
description: The primary rack-mounted NAS server & VM host for the LAN. With a ZimaBoard 2 1664 as the "beating heart," it is the most powerful server on the LAN.
tags:
  - Container Host
  - File Share
  - Hardware
  - Linux
  - Living Room
  - NAS
  - Server
  - Server Rack
  - Virtual Host
hide:
  - toc
---

![Lucide 'server-nas' icon](../assets/icons/zimaos-nas.svg){ width=200 }

# ZimaOS NAS

_Rack-Mount ZimaBoard 2_

[IceWhale Community&ensp;:services-icewhale:](https://community.zimaspace.com/){ .md-button .md-button--primary }&emsp;[ZimaOS Docs&ensp;:services-zimaos:](https://www.zimaspace.com/docs/zimaos/){ .md-button .md-button--primary }&emsp;[Backblaze B2&ensp;:services-backblaze:](https://secure.backblaze.com/user_signin.htm){ .md-button .md-button--primary }

---

![ZimaBoard 2 1664 — Single Board Server](../assets/images/zimaboard-2.png){ width=400 align=right .no-shadow }

## :symbols-info:&ensp;Device Overview

The primary rack-mounted NAS server & VM host for the local network. With a [ZimaBoard 2 1664](https://www.zimaspace.com/products/single-board2-server "Product Information"){ external-link } as the "beating heart," it is the most powerful server on the local network. It has an _x86-64_ Intel N150 quad-core CPU _(3.6 GHz)_ and 16 GB of LPDDR5 _(4800 MHz)_ RAM, and it is located in the 10-inch server rack in the living room on the main floor. It has two 2.5 Gb/s Ethernet NICs connected through the Ugreen Switch.

![status badge](https://uptime.rac3r4life.online/api/badge/124/status){ style='vertical-align: middle;' }&ensp;![uptime badge](https://uptime.rac3r4life.online/api/badge/124/uptime){ style='vertical-align: middle;' }&ensp;![zimaos version badge](https://img.shields.io/github/v/tag/IceWhaleTech/ZimaOS?sort=semver&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyBmaWxsPSIjRkZBQTAwIiB2ZXJzaW9uPSIxLjEiIHZpZXdCb3g9IjAgMCAyNCAyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48cGF0aCBkPSJtMTguMzcxIDJoLTEyLjc0MmMtMi4wMDM5IDAtMy42MjkgMS42MjUtMy42MjkgMy42Mjl2MTIuNzQyYzAgMi4wMDM5IDEuNjI1IDMuNjI5IDMuNjI5IDMuNjI5aDEyLjc0MmMyLjAwMzkgMCAzLjYyOS0xLjYyNSAzLjYyOS0zLjYyOXYtMTIuNzQyYzAtMi4wMDM5LTEuNjI1LTMuNjI5LTMuNjI5LTMuNjI5bS01LjYwMTcgOC4wODYxaDEuODk4NWMuMjEwOTUgMCAuMzgyODItLjE2Nzk4LjM4MjgyLS4zNzUwMXYtMi40NjFjMC0uMjA3MDQtLjE3MTg4LS4zNzUwMS0uMzgyODItLjM3NTAxaC0xLjg5ODV2LTEuMzQ3OGg1LjkxMDR2MS4zMzk4aC0xLjg5ODVjLS4yMTA5NSAwLS4zODI4Mi4xNjc5OC0uMzgyODIuMzc1MDF2Mi40NjFjMCAuMjA3MDQuMTcxODguMzc1MDEuMzgyODIuMzc1MDFoMS44OTg1djEuMzQzOGgtNS45MTA0em0tMS4yNDIyIDguNzUwMmgtMS4zOTQ2di0zLjYxNzNsLS41MjczNi40Mzc1Mi0xLjExNzIuOTE0MTEtMS4xMTcyLS45MjE5My0uNTI3MzYtLjQzMzZ2My42MjEyaC0xLjM5NDZ2LTYuMDA3OWgxLjM5NDZ2LjE3MTg4YzAgLjIzNDM5LjEwNTQ3LjQ1NzA0LjI4MTI2LjYwNTQ4bDEuMzU5NSAxLjEyMTEgMS4zNTk1LTEuMTI1Yy4xNzk2OS0uMTQ4NDUuMjgxMjYtLjM3MTEuMjgxMjYtLjYwNTQ4di0uMTcxODhoMS40MDIzem0wLTExLjk4aC0uMTQ0NTNjLS4yMjY1NyAwLS40NDUzMy4wODk4NDYtLjYwNTQ4LjI1MzkxbC0yLjk2MSAyLjk4ODRoMy43MTF2MS4zMjgxaC02LjA3ODN2LTEuMzI0MmguMTQ0NTNjLjIzNDM5IDAgLjQ1MzE0LS4wOTM3Ni42MTcyMS0uMjU3ODFsMi45NTMxLTIuOTg0NWgtMy43MTQ5di0xLjMyODFoNi4wNzgzem02LjAwMDIgMTEuOTgtMS42NzU4LTMuOTAyNC0xLjY3NTggMy45MDI0aC0xLjU4OThsMi4zNTk1LTUuNDkyNGMuMDcwMzEtLjE2NDA3LjA3MDMxLS4zNDc2NyAwLS41MTE3NGgxLjgwODdjLS4wNzAzMS4xNjQwNy0uMDcwMzEuMzQ3NjcgMCAuNTExNzRsMi4zNjM0IDUuNDkyNHoiLz48L3N2Zz4K&label=ZimaOS%20Linux&color=FFAA00){ style='vertical-align: middle;' }

**Hostname**

- `ZimaOS-NAS`
{ .no-bullets }

**FQDN**

- `storage-server.internal`
{ .no-bullets }
- `storage-server-2.internal`
{ .no-bullets }

**OS / Firmware**

- [:services-zimaos:&ensp;ZimaOS](https://www.zimaspace.com/zimaos "Download ZimaOS"){ external-link }
{ .no-bullets }

**Credentials**

- [:services-bitwarden:&ensp;Bitwarden](https://vault.bitwarden.com "Bitwarden Web Vault"){ external-link }
{ .no-bullets }
    - Local Network&ensp;:symbols-move-right:&ensp;"ZimaOS NAS (admin)"
    - Local Network&ensp;:symbols-move-right:&ensp;"ZimaOS NAS (bhaube)"
    - Local Network&ensp;:symbols-move-right:&ensp;"ZimaOS NAS (rpereira)"  
    - SSH keys&ensp;:symbols-move-right:&ensp;"ZimaOS NAS"

### :symbols-map-pin:&ensp;Location

- <!-- material/tags { include: [Living Room, Server Rack] } -->
{ .no-bullets } 

### :symbols-circuit-board:&ensp;Core Specs

| CPU                                 | Cores / Threads | CPU Freq. | RAM                       | GPU                              | GPU Freq. | VRAM     |
| :---------------------------------- | :-------------- | :-------- | :------------------------ | :------------------------------- | :-------- | :------- |
| :brands-intel:&nbsp;N150 _(x86-64)_ | 4C / 4T         | 3.6 GHz   | 16 GB LPDDR5 _(4800 MHz)_ | :brands-intel:&nbsp;UHD Graphics | 1.0 GHz   | _Shared_ |

## :symbols-network:&ensp;Network Configuration

| Interface { data-sort-method="number" } | Status { data-sort-method="none" }                                                                              | IP Address { data-sort-method="dotsep" } | MAC Address         | Connected To                                                                                       |
| :-------------------------------------- | :-------------------------------------------------------------------------------------------------------------- | :--------------------------------------- | :------------------ | :------------------------------------------------------------------------------------------------- |
| `eth0`                                  | ![eth0 status](https://uptime.rac3r4life.online/api/badge/122/status?label=){ style='vertical-align: middle;' } | `192.168.50.4`                           | `00:E0:4C:5B:9A:96` | [:symbols-ethernet-port:&nbsp;Ugreen Switch](ugreen_switch.md#port-map){ data-preview } _(Port 4)_ |
| `eth1`                                  | ![eth1 status](https://uptime.rac3r4life.online/api/badge/123/status?label=){ style='vertical-align: middle;' } | `192.168.50.5`                           | `00:E0:4C:5B:9A:95` | [:symbols-ethernet-port:&nbsp;Ugreen Switch](ugreen_switch.md#port-map){ data-preview } _(Port 5)_ |

| Interface { data-sort-method="number" } | VLAN { data-sort-method="number" } | FQDN                        | DNS Servers { data-sort-method="dotsep" } | Gateway { data-sort-method="dotsep" } |
| :-------------------------------------- | :--------------------------------- | :-------------------------- | :---------------------------------------- | :------------------------------------ |
| `eth0`                                  | :symbols-shield:&nbsp;VLAN50       | `storage-server.internal`   | `192.168.50.6` `192.168.50.2`             | `192.168.50.1`                        |
| `eth1`                                  | :symbols-shield:&nbsp;VLAN50       | `storage-server-2.internal` | `192.168.50.6` `192.168.50.2`             | `192.168.50.1`                        |

## :symbols-folder-tree:&ensp;Storage & Mounts

### :symbols-microchip:&ensp;Boot

| Mount Point | Drive Type | Drive Capacity { data-sort-method="filesize" } | Device Path    | File System | Encryption |
| :---------- | :--------- | :--------------------------------------------- | :------------- | :---------- | :--------- |
| `/`         | eMMC       | 64 GB                                          | `/dev/mmcblk0` | `ext4`      | -          |

### :symbols-hard-drive:&ensp;Data

| Mount Point            | Drive Type         | Drive Capacity { data-sort-method="filesize" } | Device Path    | File System | Encryption |
| :--------------------- | :----------------- | :--------------------------------------------- | :------------- | :---------- | :--------- |
| `/media/Quick-Storage` | RAID0, 2 SATA SSDs | 2 TB                                           | `/dev/md0`     | `btrfs`     | -          |
| `/media/nvme0n1p1`     | NVMe SSD           | 250 GB                                         | `/dev/nvme0n1` | `ext4`      | -          |

## :symbols-cloud:&ensp;Services & Containers

### :symbols-share:&ensp;File Sharing

- SMB  _(with Multichannel enabled)_
- NFS _(for Linux PCs)_

### :symbols-layers:&ensp;Virtualization

| OS                                                                                  | Virtual NIC | Virtual Disk Image | Status { data-sort-method="none" }                                                                                       | Role / Notes { data-sort-method="none" }                                                                                |
| :---------------------------------------------------------------------------------- | :---------- | :----------------- | :----------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------- |
| [:brands-debian:&nbsp;Debian _(trixie)_](debian_server.md#overview){ data-preview } | Bridge      | `cd175b11.qcow2`   | ![Debian Server status](https://uptime.rac3r4life.online/api/badge/119/status?label=){ style='vertical-align: middle;' } | Hosting the network's primary [Technitium](../03_services/technitium.md#deployment-details){ data-preview } DNS server. |

### :symbols-tux:&ensp;Native Linux

| Service                                                                   | Port(s) { data-sort-method="number" } | Status { data-sort-method="none" }                                                                                   | Role / Notes { data-sort-method="none" }                                           |
| :------------------------------------------------------------------------ | :-----------------------------------: | :------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------- |
| [:symbols-folder-tree:&nbsp;NFS](../03_services/nfs.md)                   |                `2049`                 | ![NFS status](https://uptime.rac3r4life.online/api/badge/128/status?label=){ style='vertical-align: middle;' }       | Remote file system access.                                                         |
| [:symbols-square-terminal:&nbsp;SSH](../03_services/ssh.md)               |                 `22`                  | ![SSH status](https://uptime.rac3r4life.online/api/badge/130/status?label=){ style='vertical-align: middle;' }       | Secure encrypted communication between two trusted hosts over an insecure network. |
| [:symbols-folder-tree:&nbsp;SMB](../03_services/smb.md)                   |                 `445`                 | ![SMB status](https://uptime.rac3r4life.online/api/badge/109/status?label=){ style='vertical-align: middle;' }       | Remote file system access.                                                         |
| [:services-wireguard:&nbsp;WireGuard](../03_services/wireguard_server.md) |                `51820`                | ![WireGuard status](https://uptime.rac3r4life.online/api/badge/210/status?label=){ style='vertical-align: middle;' } | A simple yet fast and modern VPN that utilizes state-of-the-art cryptography.      |

### :symbols-container:&ensp;Docker Container

| Service                                                                            | Port(s) { data-sort-method="number" } | Status { data-sort-method="none" }                                                                                      | Role / Notes { data-sort-method="none" }                                                             |
| :--------------------------------------------------------------------------------- | :-----------------------------------: | :---------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------- |
| [:services-apprise:&nbsp;Apprise](../03_services/apprise.md)                       |                `8100`                 | ![Authentik status](https://uptime.rac3r4life.online/api/badge/213/status?label=){ style='vertical-align: middle;' }    | A lightweight REST framework that wraps the Apprise Notification Library.                            |
| [:services-arcane:&nbsp;Arcane Manager](../03_services/arcane.md)                  |                `3552`                 | ![Authentik status](https://uptime.rac3r4life.online/api/badge/180/status?label=){ style='vertical-align: middle;' }    | Modern Docker management, designed for everyone.                                                     |
| [:services-authentik:&nbsp;Authentik](../03_services/authentik.md)                 |           `9000`<br>`9443`            | ![Authentik status](https://uptime.rac3r4life.online/api/badge/95/status?label=){ style='vertical-align: middle;' }     | An open-source Identity Provider for modern SSO. It supports SAML, OIDC, LDAP, RADIUS, and more.     |
| [:services-beszel:&nbsp;Beszel Agent](../03_services/beszel.md)                    |                `45876`                | ![Beszel status](https://uptime.rac3r4life.online/api/badge/70/status?label=){ style='vertical-align: middle;' }        | Agent for Beszel Hub *(hosted on [Pi 4B Server](pi_4b_server.md#docker-container){ data-preview })*. |
| [:services-clamav:&nbsp;ClamAV Dashboard](../03_services/clamav_dashboard.md)      |           `3310`<br>`8099`            | ![ClamAV status](https://uptime.rac3r4life.online/api/badge/82/status?label=){ style='vertical-align: middle;' }        | ClamAV security dashboard for ZimaOS.                                                                |
| [:services-cloudflare-zero-trust:&nbsp;Cloudflared](../03_services/cloudflared.md) |                `60123`                | ![Cloudflared status](https://uptime.rac3r4life.online/api/badge/61/status?label=){ style='vertical-align: middle;' }   | Secure reverse-proxy tunnel for hosting private services on the public internet.                     |
| [:services-couchdb:&nbsp;CouchDB](../03_services/couchdb.md)                       |                `5984`                 | ![CouchDB status](https://uptime.rac3r4life.online/api/badge/88/status?label=){ style='vertical-align: middle;' }       | Seamless multi-primary syncing database with an intuitive HTTP / JSON API, designed for reliability. |
| [:services-degoog:&nbsp;Degoog](../03_services/degoog.md)                          |                `4444`                 | ![Degoog status](https://uptime.rac3r4life.online/api/badge/81/status?label=){ style='vertical-align: middle;' }        | A self-hosted search engine aggregator with a comprehensive plugin / extension system.               |
| [:brands-docker:&nbsp;Docker Proxy](../03_services/docker-proxy.md)                |                `2375`                 | ![Docker Proxy status](https://uptime.rac3r4life.online/api/badge/184/status?label=){ style='vertical-align: middle;' } | Proxy over your Docker socket to restrict which requests it accepts.                                 |
| [:services-dockge:&nbsp;Dockge](../03_services/dockge.md)                          |                `5001`                 | ![Dockge status](https://uptime.rac3r4life.online/api/badge/60/status?label=){ style='vertical-align: middle;' }        | A fancy, easy-to-use and reactive self-hosted Docker `compose.yaml` stack-oriented manager.          |
| [:brands-f1:&nbsp;F1 Replay Timing](../03_services/f1_replay_timing.md)            |                `8000`                 | ![F1 Timing status](https://uptime.rac3r4life.online/api/badge/80/status?label=){ style='vertical-align: middle;' }     | Visualization of real-time track data and telemetry synced to F1 live and replays.                   |
| [:services-gitea:&nbsp;Gitea](../03_services/gitea.md)                             |            `3080`<br>`222`            | ![Gitea status](https://uptime.rac3r4life.online/api/badge/73/status?label=){ style='vertical-align: middle;' }         | Painless, self-hosted, all-in-one software development service.                                      |
| [:services-glances:&nbsp;Glances](../03_services/glances.md)                       |                `61208`                | ![Glances status](https://uptime.rac3r4life.online/api/badge/44/status?label=){ style='vertical-align: middle;' }       | A `top` / `htop` alternative for GNU / Linux, BSD, Mac OS and Windows operating systems.             |
| [:services-gotify-notification:&nbsp;Gotify](../03_services/gotify.md)             |                `8180`                 | ![Gotify status](https://uptime.rac3r4life.online/api/badge/85/status?label=){ style='vertical-align: middle;' }        | A simple server for sending and receiving messages in real-time per WebSocket.                       |
| [:services-homebox:&nbsp;Homebox](../03_services/homebox.md)                       |                `3100`                 | ![Homebox status](https://uptime.rac3r4life.online/api/badge/63/status?label=){ style='vertical-align: middle;' }       | An inventory and organization system built for the home user.                                        |
| [:services-immich:&nbsp;Immich](../03_services/immich.md)                          |                `2283`                 | ![Immich status](https://uptime.rac3r4life.online/api/badge/75/status?label=){ style='vertical-align: middle;' }        | High performance self-hosted photo and video management solution.                                    |
| [:services-netalertx:&nbsp;NetAlertX](../03_services/netalertx.md)                 |          `20211`<br>`20212`           | ![NetAlertX status](https://uptime.rac3r4life.online/api/badge/66/status?label=){ style='vertical-align: middle;' }     | Centralized network visibility and continuous asset discovery.                                       |
| [:services-nginx:&nbsp;Nginx](../03_services/nginx.md)                             |                `8080`                 | ![Nginx status](https://uptime.rac3r4life.online/api/badge/87/status?label=){ style='vertical-align: middle;' }         | The world's most popular Web Server.                                                                 |
| [:services-openspeedtest:&nbsp;OpenSpeedTest](../03_services/openspeedtest.md)     |                `3004`                 | ![OpenSpeedTest status](https://uptime.rac3r4life.online/api/badge/89/status?label=){ style='vertical-align: middle;' } | A free & open-source HTML5 network performance estimation tool.                                      |
| [:services-peanut:&nbsp;PeaNUT](../03_services/peanut.md)                          |                `8280`                 | ![PeaNUT status](https://uptime.rac3r4life.online/api/badge/215/status?label=){ style='vertical-align: middle;' }       | A tiny dashboard for network UPS tools.                                                              |
| [:services-portracker:&nbsp;Portracker](../03_services/portracker.md)              |                `4999`                 | ![Portracker status](https://uptime.rac3r4life.online/api/badge/55/status?label=){ style='vertical-align: middle;' }    | A self-hosted, real-time port monitoring and discovery tool.                                         |
| [:services-spoolman:&nbsp;Spoolman](../03_services/spoolman.md)                    |                `7912`                 | ![Spoolman status](https://uptime.rac3r4life.online/api/badge/43/status?label=){ style='vertical-align: middle;' }      | Keep track of your inventory of 3D-printer filament spools.                                          |
| [:services-syncthing-alt:&nbsp;Syncthing](../03_services/syncthing.md)             |     `8384`<br>`22000`<br>`21027`      | ![Syncthing status](https://uptime.rac3r4life.online/api/badge/35/status?label=){ style='vertical-align: middle;' }     | Open decentralized file synchronization.                                                             |
| [:symbols-square-terminal:&nbsp;ttydBridge](../03_services/ttydbridge.md)          |                `2222`                 | ![ttydBridge status](https://uptime.rac3r4life.online/api/badge/110/status?label=){ style='vertical-align: middle;' }   | A DockerApp makes it easy to use the host terminal in the Web.                                       |
| [:services-youtube-dl:&nbsp;yt-dlp WebUI](../03_services/yt-dlp_web-ui.md)         |                `3033`                 | ![yt-dlp Web-UI status](https://uptime.rac3r4life.online/api/badge/91/status?label=){ style='vertical-align: middle;' } | High performance extendable Web-UI and RPC server for `yt-dlp` with low impact on resources.         |

---

## :symbols-sticky-notes:&ensp;Maintenance & Notes

!!! zima inline end "ZimaOS"

    This server runs **ZimaOS**, an "Atomic" _(a.k.a., immutable)_ operating system.

    - Do not attempt to use `apt` to install or upgrade system packages.
    - Do not change NTP settings _(stuck on `systemd-timesyncd`)_.

    :symbols-package-open:&ensp;**Entware**

    - The [Entware](https://github.com/Entware/Entware){ external-link } package manager is installed, allowing additional packages not included in ZimaOS to be installed.
    - Additional packages can be installed to the `/opt/bin` directory with the `opkg` command.
    - Check the [Entware Wiki](https://github.com/Entware/Entware/wiki){ external-link } for documentation.

!!! config "Critical Configurations"

    :symbols-folder-tree:&ensp;**SMB Multi-Channel**

    -   SMB Multi-channel is enabled via custom edit to `/etc/samba/smb.conf` _(or ZimaOS equivalent path)_.
    { .no-bullets }
    -   **Constraint:**
    { .no-bullets }
        - Requires both Ethernet cables to be connected to the 2.5 Gb switch to achieve throughput > 2.5 Gb/s.

    ---

    See the ["Configuration"](../03_services/smb.md#configuration) section of the SMB service documentation page for server configuration details.

!!! change "NAS Protocol Change (SMB :symbols-move-right: NFS)"

    :symbols-calendar:&ensp;**Date:** 2026-02-09 <br>
    :symbols-circle-question-mark:&ensp;**Reason:** SMB latency caused slow transfers for small files. _(e.g., photos / code)_ <br>
    :symbols-activity:&ensp;**Performance:** Reduced backup time from ~10m to ~1.5m. <br>
    :symbols-monitor-smartphone:&ensp;**Affected Clients:**

    - [Ben's Desktop PC](bens_desktop.md#device-overview){ data-preview }
    - [Ben's Laptop PC](bens_laptop.md#device-overview){ data-preview }

    ---

    See the ["Configuration"](../03_services/nfs.md#configuration) section of the NFS service documentation page for server and client configuration details.

### :symbols-chevrons-left-right-ellipsis:&ensp;Macvlan Shim

Because the [Debian Server](debian_server.md) is a VM hosted directly on the ZimaOS NAS using bridged networking attached to `eth0`, the physical NIC or Linux bridge will drop intra-host "hairpin" traffic. In standard Linux bridging and Macvtap / bridge setups, an interface cannot route or reflect frames back out of the same physical port without hairpin mode enabled, preventing the hypervisor host _(`192.168.50.4`)_ from communicating directly with the guest VM _(`192.168.50.6`)_ even though outside LAN devices communicate with both just fine.

To solve this problem we need to create a Macvlan shim. Because Macvtap operating in `bridge` mode permits guest-to-guest and guest-to-macvlan communication, creating a macvlan sub-interface gives the host a distinct MAC address that the Macvtap driver will route to.

1. Create and configure the shim:

    ``` bash 
    sudo ip link add link eth0 name macvlan-shim type macvlan mode bridge
    sudo ip link set macvlan-shim up
    sudo ip route add 192.168.50.6 dev macvlan-shim
    ```

2. Verify reachability:

    ``` bash
    ping 192.168.50.6
    ```

3. Make it persistent across reboots by adding a systemd unit file:

    ``` systemd { .mono-title title="/etc/systemd/system/macvlan-shim.service" }
    --8<-- "macvlan-shim.service"
    ```

4. Enable the Systemd service:

    ``` bash
    sudo systemctl daemon-reload
    sudo systemctl enable macvlan-shim.service
    ```

--8<-- "wake-on-lan.md"

### :symbols-hard-drive-upload:&ensp;System Backup

![System Config Backup](https://healthchecks.rac3r4life.online/b/3/fb7e547c-b73e-4302-a6ea-b0df5d4baf1d.svg){ style="vertical-align: middle;" }

The ZimaOS system configuration files are backed up to the `Quick-Storage` RAID volume using a dedicated Bash script _(`system-bkp.sh`)_, then backed up to [Backblaze B2](https://www.backblaze.com/cloud-storage){ external-link } cloud storage with the rest of the network client backups using the `b2-backup-bkp.sh` script. This maintains the **3-2-1 Backup Strategy** by keeping one backed up copy locally and another in the cloud. The backup includes the configuration files in `/etc` _(network, users, hostname, SSH keys, Systemd services, etc.)_, the ZimaOS state _(apps, users, app store, file service)_, and the installed ZimaOS modules.

#### Backup Script

1. Place the backup script, `system-bkp.sh`, in the `/opt/scripts` directory.

    ``` bash { .mono-title title="/opt/scripts/system-bkp.sh" hl_lines="14 15" }
    --8<-- "code/bash/zimaos-system-bkp.sh"
    ```

2. Populate the Gotify application token variable in the backup script.
3. Set restricted permissions. Allow _ONLY_ the `root` user to have read, write, and execute permissions.

    ``` bash
    sudo chmod 700 /opt/scripts/system-bkp.sh
    ```

#### Systemd Automation

1. Create the Systemd timer unit file in the directory, `/etc/systemd/system`, and paste in the following code. Name the file to match the script's filename. _(e.g., `system-bkp.timer`)_

    ``` systemd { .mono-title title="/etc/systemd/system/system-bkp.timer" }
    --8<-- "code/systemd/system-bkp.timer"
    ```

2. Create the Systemd service unit file in the directory, `/etc/systemd/system`, and paste in the following code. Name the file to match the script's filename. _(e.g., `system-bkp.service`)_

    ``` systemd { .mono-title title="/etc/systemd/system/system-bkp.timer" }
    --8<-- "code/systemd/system-bkp.service"
    ```

3. Tell Systemd to parse the changes.

    ``` bash
    sudo systemctl daemon-reload
    ```

4. Test the new service, and check the log to make sure it completed successfully.

    ``` bash
    sudo systemctl start system-bkp.service
    sudo journalctl -u system-bkp.service -e
    ```

5. After confirming the service runs successfully, enable the timer so it survives a reboot and begins its schedule.

    ``` bash 
    sudo systemctl enable --now system-bkp.timer
    ```

### :symbols-cloud-upload:&ensp;Cloud Backup

![AppData Backup](https://healthchecks.rac3r4life.online/b/3/7a592da9-bc4e-44d8-bc9a-0c47854875fd.svg){ style="vertical-align: middle;" }&ensp;![Devices Backup](https://healthchecks.rac3r4life.online/b/3/632c4949-6b24-4943-90e0-e8cc92f59947.svg){ style="vertical-align: middle;" }&ensp;![Immich Backup](https://healthchecks.rac3r4life.online/b/3/f96a7e0b-d0cd-445e-b4c0-e81b145ce50c.svg){ style="vertical-align: middle;" }

The ZimaOS NAS is the main backup server for clients and other servers on the local network. To maintain the **3-2-1 Backup Strategy** the important data stored on the NAS is backed up to [Backblaze B2](https://www.backblaze.com/cloud-storage){ external-link } cloud storage. To automate the backup process we utilize Bash scripts that use the `rclone` command and Systemd unit files to trigger the scripts on a set schedule. Reference the [Backblaze docs](https://www.backblaze.com/docs/cloud-storage-integrate-rclone-with-backblaze-b2){ external-link } for help with `rclone` integration.

[Backup Scripts&ensp;:brands-github:](https://github.com/benhaube/zimaos-backup-scripts){ .md-button }

#### Backup Scripts

1. Put the backup scripts `b2-appdata-bkp.sh`, `b2-backup-bkp.sh`, and `b2-immich-bkp.sh`  into the `/opt/scripts` directory.

    ``` bash
    sudo mkdir -p /opt/scripts
    sudo cp b2-*-bkp.sh /opt/scripts
    ```

2. Populate the Gotify application token variables in the backup scripts.
3. Set restricted permissions. Allow _ONLY_ the `root` user to have read, write, and execute permissions.

    ``` bash
    sudo chmod 700 /opt/scripts/b2-*-bkp.sh
    ```

#### Systemd Automation { #automate-with-systemd }

1. Create the Systemd timer unit files in the directory, `/etc/systemd/system`, and paste in the following code. Name the files to match the script's filename. _(e.g., `b2-appdata-bkp.timer`)_

    ``` systemd { .mono-title title="/etc/systemd/system/b2-appdata-bkp.timer" }
    --8<-- "b2-appdata-bkp.timer"
    ```

    ``` systemd { .mono-title title="/etc/systemd/system/b2-backup-bkp.timer" }
    --8<-- "b2-backup-bkp.timer"
    ```

    ``` systemd { .mono-title title="/etc/systemd/system/b2-immich-bkp.timer" }
    --8<-- "b2-immich-bkp.timer"
    ```

2. Create the Systemd service unit files in the directory, `/etc/systemd/system`, and paste in the following code. Name the files to match the script's filename. _(e.g., `b2-appdata-bkp.service`)_

    ``` systemd { .mono-title title="/etc/systemd/system/b2-appdata-bkp.service" }
    --8<-- "b2-appdata-bkp.service"
    ```

    ``` systemd { .mono-title title="/etc/systemd/system/b2-backup-bkp.service" }
    --8<-- "b2-backup-bkp.service"
    ```

    ``` systemd { .mono-title title="/etc/systemd/system/b2-immich-bkp.service" }
    --8<-- "b2-immich-bkp.service"
    ```

3. Tell Systemd to parse the changes.

    ``` bash
    sudo systemctl daemon-reload
    ```

4. Test the new services, and check the logs to make sure they completed successfully.

    ``` bash
    sudo systemctl start b2-{script}-bkp.service
    sudo journalctl -u b2-{script}-bkp.service -e
    ```

5. After confirming the services run successfully, enable the timers so they survive a reboot and begin their schedule.

    ``` bash 
    sudo systemctl enable --now b2-*-bkp.timer
    ```

6. Verify the timers are active with the following command.

    ``` bash
    systemctl list-timers --all
    ```

    ``` shell-session title="Example Output"
    NEXT                          LEFT LAST                              PASSED UNIT                          ACTIVATES                      
    Thu 2026-09-10 00:04:10 EDT     8h -                                      - b2-backup-bkp.timer           b2-backup-bkp.service
    Thu 2026-09-10 01:03:06 EDT     9h -                                      - b2-immich-bkp.timer           b2-immich-bkp.service
    Thu 2026-09-10 11:19:42 EDT    19h Wed 2026-09-09 11:19:42 EDT 4h 33min ago systemd-tmpfiles-clean.timer  systemd-tmpfiles-clean.service
    Sun 2026-09-13 00:04:23 EDT 3 days -                                      - b2-appdata-bkp.timer          b2-appdata-bkp.service
    Mon 2026-09-14 00:52:53 EDT 4 days -                                      - fstrim.timer                  fstrim.service
    -                                - Mon 2026-09-07 11:04:41 EDT   2 days ago cron-watchdog.timer           cron-watchdog.service
    -                                - Mon 2026-09-07 11:04:47 EDT   2 days ago zfw-ui-watchdog.timer         zfw-ui-watchdog.service
    -                                - Mon 2026-09-07 11:04:41 EDT   2 days ago zima-vm-extras-watchdog.timer zima-vm-extras-watchdog.service

    8 timers listed.
    ```

### :symbols-broom-sparkles:&ensp;System Cleanup

Over time the Docker container management system builds up a lot of stale data which can fill up the system drive. This data includes temporary cache, unused containers, dangling volumes, and old or outdated images. To keep the Docker system from accumulating too much unwanted data we have written a script to perform a Docker system cleanup, and a separate script to clean up files in the `/tmp` directory more than 7 days old.

Both scripts are automated using Systemd unit files. The `docker-cleanup.sh` script will run weekly on Mondays at 10:00 UTC, and the `tmp-cleanup.sh` script will run weekly on Sundays at 08:00 UTC. Built into both of the scripts is a push notification sent through the [Gotify](../03_services/gotify.md) server to report cleanup success or failure as well as how much data was removed.

#### Docker Files

1.  Place the `docker-cleanup.sh` Bash script in the `/opt/scripts` directory.

    ``` bash { .mono-title title="/opt/scripts/docker-cleanup.sh" hl_lines="3 4" }
    --8<-- "docker-cleanup_zima.sh"
    ```

2.  Give restricted read permissions to the script to ensure only the `root` user can read the Gotify token. The script should be executable by all users and groups with read and write permissions for the `root` user only.

    ``` bash
    sudo chmod 711 /opt/scripts/docker-cleanup.sh

    # Example
    -rwx--x--x 1 root root 1089 Oct 10 14:19 docker-cleanup.sh
    ```

3.  Create the Systemd service unit file in the `/etc/systemd/system` directory.

    ``` systemd { .mono-title title="/etc/systemd/system/docker-cleanup.service" }
    --8<-- "docker-cleanup.service"
    ```

4.  Create the Systemd timer unit file in the `/etc/systemd/system` directory.

    ``` systemd { .mono-title title="/etc/systemd/system/docker-cleanup.timer" }
    --8<-- "docker-cleanup.timer"
    ```

5.  Reload Systemd to load the new unit files.

    ``` bash
    sudo systemctl daemon-reload
    ```

6.  Enable the Systemd timer unit.

    ``` bash
    sudo systemctl enable --now docker-cleanup.timer
    ```

7.  Run the Systemd service manually to test the script, and watch for the Gotify notification.

    ``` bash
    sudo systemctl start docker-cleanup.service
    ```

8.  Use either of the following commands to see the logs and check the status of the service.

    ``` bash
    sudo systemctl status docker-cleanup.service
    sudo journalctl -u docker-cleanup.service
    ```

#### Temp Files

1.  Place the `tmp-cleanup.sh` Bash script in the `/opt/scripts` directory.

    ``` bash { .mono-title title="/opt/scripts/docker-cleanup.sh" hl_lines="3 4" }
    --8<-- "code/bash/tmp-cleanup_zima.sh"
    ```

2.  Give restricted read permissions to the script to ensure only the `root` user can read the Gotify token. The script should be executable by all users and groups with read and write permissions for the `root` user only.

    ``` bash
    sudo chmod 711 /opt/scripts/tmp-cleanup.sh

    # Example
    -rwx--x--x 1 root root 1089 Oct 10 14:19 tmp-cleanup.sh
    ```

3.  Create the Systemd service unit file in the `/etc/systemd/system` directory.

    ``` systemd { .mono-title title="/etc/systemd/system/tmp-cleanup.service" }
    --8<-- "tmp-cleanup.service"
    ```

4.  Create the Systemd timer unit file in the `/etc/systemd/system` directory.

    ``` systemd { .mono-title title="/etc/systemd/system/tmp-cleanup.timer" }
    --8<-- "tmp-cleanup.timer"
    ```

5.  Reload Systemd to load the new unit files.

    ``` bash
    sudo systemctl daemon-reload
    ```

6.  Enable the Systemd timer unit.

    ``` bash
    sudo systemctl enable --now tmp-cleanup.timer
    ```

7.  Run the Systemd service manually to test the script, and watch for the Gotify notification.

    ``` bash
    sudo systemctl start tmp-cleanup.service
    ```

8.  Use either of the following commands to see the logs and check the status of the service.

    ``` bash
    sudo systemctl status tmp-cleanup.service
    sudo journalctl -u tmp-cleanup.service
    ```

--8<-- "nerd-fonts.md"

### :symbols-rocket:&ensp;Starship Terminal Prompt

![release badge](https://img.shields.io/github/v/release/starship/starship?label=Starship&color=%23E71467){ style="vertical-align: middle;" }

The Starship terminal prompt is a cross-platform, cross-shell application that replaces the standard shell prompt on your Android, BSD, Windows, Linux, or MacOS computer. It is compatible with Bash, Cmd, Elvish, Fish, Ion, Nutshell, Powershell, Tcsh, Xonsh, and Zsh.

[Starship&ensp;:brands-github:](https://github.com/starship/starship){ .md-button }

#### Install

1.  Install the latest Starship version in the `/opt/bin` directory:

    ``` bash  
    # Download install script
    sudo curl -sS https://starship.rs/install.sh -o /opt/scripts/starship-install.sh

    # Set execute permission
    sudo chmod +x /opt/scripts/starship-install.sh

    # Execute install script
    sudo sh /opt/scripts/starship-install.sh -b /opt/bin
    ```

2.  Add init script to `~/.bashrc`:

    ``` bash 
    eval "$(starship init bash)"
    ```

3.  Copy the `starship.toml` config file into the `~/.config` directory:

    ``` bash 
    sudo cp starship.toml .config/
    ```

    ``` toml { .mono-title title="~/.config/starship.toml" }
    --8<-- "starship-zimaos.toml"
    ```

#### Auto Update

1.  Download the Starship install script to the `/opt/scripts` directory, and save with the filename `starship-install.sh`:

    ``` bash
    sudo curl -sS https://starship.rs/install.sh -o /opt/scripts/starship-install.sh
    ```

2.  Give the script execute permission:

    ``` bash
    sudo chmod +x /opt/scripts/starship-install.sh
    ```

3.  Create the Systemd service unit file:

    ``` systemd { .mono-title title="/etc/systemd/system/starship-update.service" }
    [Unit]
    Description=Weekly Starship.rs update script

    [Service]
    Type=oneshot
    ExecStart=/opt/scripts/starship-install.sh -f -b /opt/bin

    [Install]
    WantedBy=multi-user.target
    ```

4.  Create the Systemd timer unit file:

    ``` systemd { .mono-title title="/etc/systemd/system/starship-update.timer" }
    [Unit]
    Description=Run weekly Starship.rs update script

    [Timer]
    OnCalendar=Sun 05:00:00
    Persistent=true
    RandomizedDelaySec=5m

    [Install]
    WantedBy=timers.target
    ```

5.  Reload Systemd daemons and enable timer unit:

    ``` bash
    sudo systemctl daemon-reload
    sudo systemctl enable --now starship-update.timer
    ```

### :symbols-log-in:&ensp;Fastfetch Login Preset

![Fastfetch Login Preset on ZimaOS NAS](../assets/screenshots/fastfetch-zimaos-nas-light.png#only-light){ width=320 align=right .on-glb }
![Fastfetch Login Preset on ZimaOS NAS](../assets/screenshots/fastfetch-zimaos-nas-dark.png#only-dark){ width=320 align=right .on-glb }

![fastfetch release badge](https://img.shields.io/github/v/tag/fastfetch-cli/fastfetch?sort=semver&label=Fastfetch&color=0172B1){ style="vertical-align: middle;" }&ensp;![login preset release badge](https://img.shields.io/github/v/tag/benhaube/fastfetch-login-preset?sort=semver&label=Login%20Preset&color=0172B1){ style="vertical-align: middle;" }

The Fastfetch Login Preset prints a customized Fastfetch output that shows relevant information every time a new terminal session is started. All variants of the preset are hosted in a code repository on GitHub. Including a custom ASCII art version of the ZimaOS logo.

[Fastfetch&ensp;:brands-github:](https://github.com/fastfetch-cli/fastfetch){ .md-button }&emsp;[Login Preset&ensp;:brands-github:](https://github.com/benhaube/fastfetch-login-preset){ .md-button }

#### Install

1.  Download the `fastfetch-install.sh` script from my [GitHub](https://github.com/benhaube/fastfetch-login-preset){ external-link } repository to the `/tmp` directory:

    ``` bash 
    cd /tmp
    curl -fsSLO https://raw.githubusercontent.com/benhaube/fastfetch-login-preset/refs/heads/master/fastfetch-install.sh
    ```

2.  Move the install script into the `/opt/scripts` directory, and give it permission to execute:

    ``` bash
    sudo mv fastfetch-install.sh /opt/scripts && sudo chown root:root /opt/scripts/fastfetch-install.sh && sudo chmod 755 /opt/scripts/fastfetch-install.sh
    ```

3.  Run the `fastfetch-install.sh` shell script to install the latest version of fastfetch into the `/opt/bin` directory:

    ``` bash
    sudo ./opt/scripts/fastfetch-install.sh
    ```

#### Auto Update

1. Create the Systemd service unit file:

    ``` bash
    sudo nano /etc/systemd/system/fastfetch-update.service
    ```

    ``` systemd { .mono-title title="/etc/systemd/system/fastfetch-update.service" }
    [Unit]
    Description=Weekly Fastfetch update script

    [Service]
    Type=oneshot
    ExecStart=/opt/scripts/fastfetch-install.sh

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

#### Configure Preset

1.  Copy the `login.jsonc` preset file into the presets directory:

    ``` bash 
    sudo cp login.jsonc /opt/share/fastfetch/presets
    ```

2. Create the `/logos` directory:

    ``` bash
    sudo mkdir -p /opt/share/fastfetch/logos
    ```

3. Copy the ASCII art logo file, `zimaos.txt` to the logos directory:

    ``` bash
    sudo cp zimaos.txt /opt/share/fastfetch/logos
    ```

4.  Add the `fastfetch` command to the `~/.bashrc` file to run on login:

    ``` bash 
    echo "" && fastfetch -c login # (1)!
    ```

    1. The `#!bash echo ""` command inserts a blank line above the Fastfetch printout. The symbols `&&` tell Bash to run the first command then the second command in order.

#### Config Files

``` json { .mono-title title="/opt/share/fastfetch/presets/login.jsonc" }
--8<-- "code/config/fastfetch-login-zimaos.jsonc"
```

1.  Sets the width of the percentage bars.
2.  **Options:**

    - `1` = number
    - `2` = bar
    - `3` = both
    - `9` = colored number

3.  **Options:**

    - `string`
    - `icon`
    - `both`
    - `none`

4.  Aligns all keys to this uniform width.
5.  Sets the separator symbol used between the keys and values.

``` text { .mono-title title="/opt/share/fastfetch/logos/zimaos.txt" }
--8<-- "code/config/fastfetch-logo-zimaos.txt"
```

### :symbols-layout-grid-plus:&ensp;ZimaOS Module Manager

![release badge](https://img.shields.io/github/v/release/chicohaager/modmanager?label=Module%20Manager&color=234B3E){ style="vertical-align: middle;" }

Use Module Manager for ZimaOS to hide or restore built-in apps _(e.g., Photos, PeerDrop, ZVM, Backup)_ and install / update GitHub system extension modules using the `zpkg` command. Hiding a built-in module from the ZimaOS dashboard does not delete it unless you ask it to. Clicking "Restore" brings the module back up exactly as ZimaOS shipped it.

[Module Manager&ensp;:brands-github:](https://github.com/chicohaager/modmanager){ .md-button }

#### Install

1. Download the latest release from [Github](https://github.com/chicohaager/modmanager/releases/latest){ external-link }.

    ``` bash
    cd /tmp
    curl -fsSLO https://github.com/chicohaager/modmanager/releases/latest/download/modmanager-amd64.raw
    curl -fsSLO https://github.com/chicohaager/modmanager/releases/latest/download/modmanager-amd64.raw.sha256
    ```

2. Verify the sha256 checksum.

    ``` bash
    sha256sum -c modmanager-amd64.raw.sha256 # (1)!
    ```

    1. Must print: `modmanager-amd64.raw: OK`

3. Rename the `.raw` file.

    ``` bash
    mv modmanager-amd64.raw modmanager.raw
    ```

4. Install the package.

    ``` bash
    sudo zpkg install /tmp/modmanager.raw
    ```

!!! note

    Updating by hand requires restarting the service. To update Module Manager manually use the following command after downloading the latest `.raw` package.

    ``` bash
    sudo zpkg install --force /tmp/modmanager.raw && sudo systemctl daemon-reload && sudo systemctl restart modmanager
    ```

### :symbols-clock-fading:&ensp;Zima Cron

![release badge](https://img.shields.io/github/v/release/chicohaager/cron?label=Zima%20Cron&color=234B3E){ style="vertical-align: middle;" }

A modern, reliable task scheduler for ZimaOS with a completely redesigned web interface. Replaces the previous cron implementation with improved task persistence, advanced scheduling options, and comprehensive notification support. The Cron module can be installed / updated manually or via Module Manager.

[Zima Cron&ensp;:brands-github:](https://github.com/chicohaager/cron){ .md-button }

#### Manual Install

1.  Download the latest release from [GitHub](https://github.com/chicohaager/cron/releases/latest){ external-link }.

    ``` bash 
    wget https://github.com/chicohaager/cron/releases/download/<version>/cron.raw
    ```

2.  Copy the `cron.raw` package into the `/tmp` directory on the server:

    ``` bash 
    scp cron.raw admin@ZimaOS-NAS:/tmp/
    ```

3.  Install the package:

    ``` bash 
    ssh admin@ZimaOS-NAS
    sudo zpkg install /tmp/cron.raw
    ```

!!! note

    :symbols-folder-git-2:&ensp;**Data Directory**

    :    The task configurations and logs are stored in `/media/nvme0n1p1/AppData/cron/`

    :symbols-rotate-ccw:&ensp;**Persistence**

    :    Tasks are persisted to disk and automatically restored after system restart using the Systemd unit, `cron.service`. This fixes the known issue where tasks did not continue after a reboot in previous versions.

    ---

    Open **Zima Cron** from the [ZimaOS dashboard](http://storage-server.internal){ external-link }, or directly at <http://storage-server.internal/modules/cron/>.

### :symbols-brick-wall-fire:&ensp;Zima Firewall

![release badge](https://img.shields.io/github/v/release/chicohaager/zfw?label=ZFW%20Firewall&color=234B3E){ style="vertical-align: middle;" }

Host firewall for ZimaOS &mdash; a standalone module with a web UI and a live security dashboard. Default-drop `INPUT` allowlist + `DOCKER-USER` blocklist, IPv6-aware, dead-man Safe-Apply, GeoIP, threat detection.

[ZFW Firewall&ensp;:brands-github:](https://github.com/chicohaager/zfw){ .md-button }

#### Install

1.  Download the latest release from [GitHub](https://github.com/chicohaager/zfw/releases/latest){ external-link }.

    ``` bash 
    wget https://github.com/chicohaager/zfw/releases/download/<version>/zfw-<version>-amd64.tar.gz
    ```

2.  Copy the compressed archive into the `/tmp` directory on the server:

    ``` bash 
    scp zfw-<version>-amd64.tar.gz admin@ZimaOS-NAS:/tmp/
    ```

3.  Extract the archive, enter the directory, and run the `install.sh` script:

    ``` bash 
    ssh admin@ZimaOS-NAS 
    cd /tmp && tar xzf zfw-<version>-amd64.tar.gz && cd zfw-*
    sudo sh install.sh
    ```

!!! note

    The script, `install.sh`, places the sysext module in `/var/lib/extensions/`, installs the engine script to `/media/ZimaOS-HD/zfw/zfw` _(root:root, 0700)_, verifies the module checksum, merges the sysext and (re)starts `zfw-ui.service`. Re-run it any time to update an install in place.

    ---

    Open **Zima Firewall** from the [ZimaOS dashboard](http://storage-server.internal){ external-link } _(ZFW Firewall)_, or directly at <http://storage-server.internal/modules/zfw/index.html>.

### :symbols-waypoints:&ensp;WireGuard Tools

![release badge](https://img.shields.io/github/v/release/chicohaager/zimaos-wireguard-sysext?label=ZimaOS%20WireGuard&color=88171A){ style="vertical-align: middle;" }

WireGuard Tools _(`wg`, `wg-quick`)_ for ZimaOS is a Systemd-sysext module with a dashboard tile and web-UI for creating and managing WireGuard tunnels and clients. The WireGuard service can also be managed in the CLI with the `wg` and `wg-quick` commands. The WireGuard Tools module can be installed / updated manually or through Module Manager.

[WireGuard Tools&ensp;:brands-github:](https://github.com/chicohaager/zimaos-wireguard-sysext){ .md-button }

#### Manual Install

1. Download the latest release from [GitHub](https://github.com/chicohaager/zimaos-wireguard-sysext/releases/latest){ external-link }.

    ``` bash
    cd /tmp
    curl -fsSLO https://github.com/chicohaager/zimaos-wireguard-sysext/releases/latest/download/wireguard-amd64.raw
    curl -fsSLO https://github.com/chicohaager/zimaos-wireguard-sysext/releases/latest/download/wireguard-amd64.raw.sha256
    ```

2. Verify the sha256 checksum.

    ``` bash
    sha256sum -c wireguard-amd64.raw.sha256 # (1)! 
    ```

    1. Must print: `wireguard-amd64.raw: OK`

3. Rename the `.raw` file.

    ``` bash
    mv wireguard-amd64.raw wireguard.raw
    ```

4. Install the package.

    ``` bash
    sudo zpkg install /tmp/wireguard.raw
    ```

### :symbols-terminal:&ensp;Admin Tools

![release badge](https://img.shields.io/github/v/release/chicohaager/zimaos-admintools-sysext?label=ZimaOS%20Admin%20Tools&color=234B3E){ style="vertical-align: middle;" }

Admin Tools for ZimaOS is a Systemd-sysext module with a dashboard tile that installs and manages useful CLI tools for administrators. The Admin Tools module can be installed / updated manually or through Module Manager. The CLI tools installed include `diff`, `strace`, `tcpdump`, `socat`, `7z`, `iotop`, `iftop`, `screen`, `mosh`, `nsenter`, `pv`, and `ping`. The tools come from Debian stable and receive Debian's security fixes. Some upstream projects are further ahead _(`strace`, `tcpdump`)_; a new module release picks up whatever Debian 13 ships then.

[Admin Tools&ensp;:brands-github:](https://github.com/chicohaager/zimaos-admintools-sysext){ .md-button }

#### Manual Install

1. Download the latest release from [GitHub](https://github.com/chicohaager/zimaos-wireguard-sysext/releases/latest){ external-link }.

    ``` bash
    cd /tmp
    curl -fsSLO https://github.com/chicohaager/zimaos-admintools-sysext/releases/latest/download/admintools-amd64.raw
    curl -fsSLO https://github.com/chicohaager/zimaos-admintools-sysext/releases/latest/download/admintools-amd64.raw.sha256
    ```

2. Verify the sha256 checksum.

    ``` bash
    sha256sum -c admintools-amd64.raw.sha256 # (1)! 
    ```

    1. Must print: `admintools-amd64.raw: OK`

3. Rename the `.raw` file.

    ``` bash
    mv admintools-amd64.raw admintools.raw
    ```

4. Install the package.

    ``` bash
    sudo zpkg install /tmp/admintools.raw
    ```
