---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: services/wireguard
title: WireGuard
subtitle: A Simple, Modern VPN
description: An extremely simple yet fast and modern VPN that utilizes state-of-the-art cryptography.
tags:
  - Active
  - Infrastructure
  - Native
  - Network
  - Remote Access
  - Service
  - VPN
hide:
  - toc
---

![WireGuard-Zima Icon](../assets/icons/wireguard-zima.svg){ width=200 }

# WireGuard

_A Simple, Modern VPN_

[GitHub&ensp;:brands-github:](https://github.com/chicohaager/zimaos-wireguard-sysext){ .md-button .md-button--primary }&emsp;[Documentation&ensp;:symbols-files:](https://www.wireguard.com/){ .md-button .md-button--primary }

---

![WireGuard settings on ZimaOS NAS](../assets/screenshots/wireguard-zima-light.png#only-light){ width=400 align=right .on-glb }
![WireGuard settings on ZimaOS NAS](../assets/screenshots/wireguard-zima-dark.png#only-dark){ width=400 align=right .on-glb }

## :symbols-info:&ensp;Overview

An extremely simple yet fast and modern VPN that utilizes state-of-the-art cryptography.

![status badge](https://uptime.rac3r4life.online/api/badge/211/status){ style='vertical-align: middle;' }&ensp;![uptime badge](https://uptime.rac3r4life.online/api/badge/211/uptime){ style='vertical-align: middle;' }&ensp;![release badge](https://img.shields.io/github/v/release/chicohaager/zimaos-wireguard-sysext?label=Release&color=881C20){ style='vertical-align: middle;' }

**Port(s)**

- `41820`
{ .no-bullets }
- `51820`
{ .no-bullets }

**URL / Access**

-   :symbols-waypoints:&ensp;Server Endpoint(s):
{ .no-bullets }
    - `rac3r4life.myaddr.dev:41820`
    - `rac3r4life.myaddr.dev:51820`
-   :symbols-monitor-cog:&ensp;Web UI Admin:
{ .no-bullets }
    - <https://asusrouter.internal:8443/Advanced_VPNServer_Content.asp>
    - <http://storage-server.internal/modules/wireguard/index.html>

**Credentials**

-   [:services-bitwarden:&ensp;Bitwarden](https://vault.bitwarden.com "Bitwarden Web Vault"){ external-link }
{ .no-bullets }
    -   _Web UI login credentials:_
        - Local Network&ensp;:symbols-move-right:&ensp;"ASUS Router"
        - Local Network&ensp;:symbols-move-right:&ensp;"ZimaOS NAS (admin)"
    -   _Server info & client `*.conf` files:_
        - Local Network&ensp;:symbols-move-right:&ensp;"WireGuard Server (Asus Router)"
        - Local Network&ensp;:symbols-move-right:&ensp;"WireGuard Server (ZimaOS NAS)"

**Client Profiles**

-   :symbols-router:&ensp;ASUS RT-BE92U:
{ .no-bullets }
    - `Ben's-Phone`
    - `Ben's-Laptop`
    - `Rob's-Phone`
    - `Rob's-Laptop`
-   :symbols-server-nas:&ensp;ZimaOS NAS:
{ .no-bullets }
    - `ben-laptop`
    - `ben-phone`
    - `rob-laptop`
    - `rob-phone`

## :symbols-package-search:&ensp;Deployment Details

| Host Device                                                            | Method                          | Container Name | Image | Status { data-sort-method="none" }                                                                               | Port(s) |
| :--------------------------------------------------------------------- | :------------------------------ | :------------- | :---- | :--------------------------------------------------------------------------------------------------------------- | :------ |
| [:symbols-router:&nbsp;ASUS RT-BE92U](../02_hardware/asus_rt-be92u.md) | :symbols-tux:&nbsp;Native Linux | `-`            | `-`   | ![status badge](https://uptime.rac3r4life.online/api/badge/114/status?label=){ style='vertical-align: middle;' } | `41820` |
| [:symbols-server-nas:&nbsp;ZimaOS NAS](../02_hardware/zimaos_nas.md)   | :symbols-tux:&nbsp;Native Linux | `-`            | `-`   | ![status badge](https://uptime.rac3r4life.online/api/badge/210/status?label=){ style='vertical-align: middle;' } | `51820` |

---

## :symbols-settings:&ensp;Configuration

The local network has two WireGuard servers on separate hardware to maintain a redundant, high-availability setup; ensuring remote access remains functional at all times as long as the WAN connection is active. The main WireGuard server operates directly on the network's main Asus router, and the backup server runs on the ZimaOS NAS.

### :symbols-router:&ensp;Asus Router

![release badge](https://img.shields.io/github/v/tag/Asuswrt-Merlin/asuswrt-merlin.ng?sort=semver&label=Release&color=1982FF){ style='vertical-align: middle;' }

The [Asuswrt-Merlin](https://www.asuswrt-merlin.net/){ external-link } firmware on the Asus RT-BE92U wireless router has a built-in WireGuard server. To enable the server and configure clients you simply need to log into the router's Web UI and navigate to the VPN server configuration page.

[Asuswrt-Merlin.ng&ensp;:brands-github:](https://github.com/Asuswrt-Merlin/asuswrt-merlin.ng){ .md-button }

1.  Log into the [ASUS Router's Web UI](https://asusrouter.internal:8443){ external-link } and navigate to the **"Advanced VPN Server Content"** page.

    ![ASUS Router navigation to VPN settings](../assets/screenshots/asus_router_advanced_vpn_server_content.png){ .on-glb width=500 }

2.  Select **"General"** in the drop-down menu to add / remove / edit clients, change the tunnel IP address, change the listening port, or turn on / off intranet access.

    ![ASUS Router WireGuard "General" settings](../assets/screenshots/asus_router_wireguard_general.png){ .on-glb width=500 }

3.  Select **"Advanced Settings"** in the drop-down menu to configure DNS, IPv6 NAT, persistent keepalive, and change the server's pre-shared key.

    ![ASUS Router WireGuard "Advanced" settings](../assets/screenshots/asus_router_wireguard_advanced.png){ .on-glb width=500 }

### :symbols-server-nas:&ensp;ZimaOS NAS

![release badge](https://img.shields.io/github/v/release/chicohaager/zimaos-wireguard-sysext?label=Release&color=881C20){ style='vertical-align: middle;' }

The ZimaOS kernel has WireGuard _(`CONFIG_WIREGUARD=m`)_, but not the tools to use it. The **WireGuard Tools for ZimaOS** module adds them. To install and configure the WireGuard server on the ZimaOS NAS, you need to access the server via [SSH](ssh.md) to install the module. The module adds a Web UI for easy configuration, and a tile shortcut to the ZimaOS server dashboard.

[WireGuard Tools&ensp;:brands-github:](https://github.com/chicohaager/zimaos-wireguard-sysext){ .md-button }

#### Install

1.  Download the latest release version of the module's `*.raw` package:

    ``` bash
    cd /tmp
    curl -fsSLO https://github.com/chicohaager/zimaos-wireguard-sysext/releases/latest/download/wireguard-amd64.raw
    curl -fsSLO https://github.com/chicohaager/zimaos-wireguard-sysext/releases/latest/download/wireguard-amd64.raw.sha256
    ```

2.  Verify the package's integrity by comparing the checksum:

    ``` bash
    sha256sum -c wireguard-amd64.raw.sha256
    ```

3.  Rename the package to `wireguard.raw`:

    ``` bash
    mv wireguard-amd64.raw wireguard.raw # (1)! 
    ```

    1. The `zpkg` package manager takes the module name from the file name.

4.  Install the package and reload the Systemd daemons:

    ``` bash
    sudo zpkg install /tmp/wireguard.raw
    sudo systemctl daemon-reload
    ```

#### CLI Usage

The **WireGuard Tools for ZimaOS** module can be configured either from the Web UI or in the CLI while accessing the server via [SSH](ssh.md).

1.  Create the data directory:

    ``` bash
    sudo mkdir -p /DATA/AppData/wireguard
    ```

2.  Create and edit the server configuration file in the `nano` text editor as the root user:

    ``` bash
    sudo nano /DATA/AppData/wireguard/wg0.conf # (1)!
    ```

    1. A normal `wg-quick` config; the file name is the interface name.

3.  Start the WireGuard interface now and on every boot:

    ``` bash
    sudo wireguard-zima enable wg0 # (1)!
    ```

    1. Replace `enable` with `disable` to disable the interface and keep it from restarting on every boot.

4.  Check the status of the WireGuard interface with the following command:

    ``` bash
    wireguard-zima status wg0
    ```

!!! tip

    You can generate a new key pair using the following command:

    ``` bash
    wg genkey | tee privatekey | wg pubkey > publickey
    ```

    To apply changes to the peer list without dropping the tunnel you can reload the service with the following command:

    ``` bash
    systemctl reload wireguard@wg0
    ```

### :symbols-square-activity:&ensp;Monitoring

The WireGuard servers are monitored for their up / down status with [Uptime Kuma](uptime_kuma.md) using a **push** monitor. Instead of polling the server from the outside, the separate server reports its own health on a schedule. We run a simple cron job or systemd timer on the server every minute that checks if the interface is up.

#### Asus Router

1.  Create the script that checks the status of the WireGuard interface:

    ``` sh
    nano /jffs/scripts/wg-heartbeat.sh
    ```

    ``` sh { .mono-title title="/jffs/scripts/wg-heartbeat.sh" hl_lines="4" }
    #!/bin/sh

    WG_IFACE="wgs1"
    TOKEN=ping-token # (1)!
    PUSH_URL="https://your-uptime-kuma.domain/api/push/$TOKEN"  

    if ip link show "$WG_IFACE" 2>/dev/null | grep -q "UP"; then
        curl -fsS -m 10 "${PUSH_URL}?status=up&msg=OK&ping=" >/dev/null
    else
        curl -fsS -m 10 "${PUSH_URL}?status=down&msg=${WG_IFACE}+down&ping=" >/dev/null
    fi
    ```

    1. The ping token is listed inside the Push monitor on the [Uptime Kuma](uptime_kuma.md) dashboard.

2.  Make the script executable:

    ``` sh
    chmod +x /jffs/scripts/wg-heartbeat.sh
    ```

3.  Test run the script manually from the SSH prompt to confirm the Uptime Kuma Push monitor immediately logs a green `OK` heartbeat:

    ``` sh
    /jffs/scripts/wg-heartbeat.sh
    ```

4.  Create the cron job using the `cru` command:

    ``` sh
    cru a wg_heartbeat "* * * * * /jffs/scripts/wg-heartbeat.sh"
    ```

    ??? note

        Standard `crontab` edits are wiped on reboot in Asuswrt-Merlin. To make the cron job survive reboots, you must register it using `cru` in `/jffs/scripts/services-start`.

    Verification:

    :   Run the command, `cru l`, to confirm the `wg_heartbeat` entry is listed, then watch Uptime Kuma for 2–3 minutes to verify steady heartbeats.
        ``` shell-session { title="Example Output" }
        Admin@RT-BE92U-FAF0:/tmp/home/root# cru l
        45 */6 * * * /jffs/addons/amtm/routerdate cron #amtm_RouterDate#
        5 0 * * * /jffs/scripts/scribe LogRotate #scribeLogRotate#
        ---
        ---
        * * * * * /jffs/scripts/wg-heartbeat.sh #wg_heartbeat#
        ```

#### ZimaOS NAS

1.  Create the script that checks the status of the WireGuard interface:

    ``` bash
    sudo nano /opt/scripts/wg-heartbeat.sh
    ```

    ``` bash { .mono-title title="/opt/scripts/wg-heartbeat.sh" hl_lines="5" }
    #!/usr/bin/env bash
    set -euo pipefail

    WG_IFACE="wg0"
    TOKEN=ping-token # (1)!
    PUSH_URL="https://uptime.rac3r4life.online/api/push/$TOKEN"

    if ip link show "$WG_IFACE" 2>/dev/null | grep -qE "state (UP|UNKNOWN)"; then
        curl -fsS -m 10 "${PUSH_URL}?status=up&msg=OK&ping=" >/dev/null
    else
        curl -fsS -m 10 "${PUSH_URL}?status=down&msg=${WG_IFACE}+down&ping=" >/dev/null
    fi
    ```

    1. The ping token is listed inside the Push monitor on the [Uptime Kuma](uptime_kuma.md) dashboard.

2.  Make the script executable and only readable by the `root` user:

    ``` bash
    sudo chmod 711 /opt/scripts/wg-heartbeat.sh
    ```

3.  Test run the script manually from the SSH prompt to confirm the Uptime Kuma Push monitor immediately logs a green `OK` heartbeat:

    ``` bash
    sudo /opt/scripts/wg-heartbeat.sh
    ```

4.  Create the Systemd `wg-heartbeat.timer` unit file:

    ``` bash
    sudo nano /etc/systemd/system/wg-heartbeat.timer
    ```

    ``` systemd { .mono-title title="/etc/systemd/system/wg-heartbeat.timer" }
    [Unit]
    Description=Run WireGuard Heartbeat every minute

    [Timer]
    OnBootSec=30s
    OnUnitActiveSec=60s
    AccuracySec=5s

    [Install]
    WantedBy=timers.target
    ```

5.  Create the Systemd `wg-heartbeat.service` unit file:

    ``` bash
    sudo nano /etc/systemd/system/wg-heartbeat.service
    ```

    ``` systemd { .mono-title title="/etc/systemd/system/wg-heartbeat.service" }
    [Unit]
    Description=WireGuard Uptime Kuma Heartbeat
    After=network-online.target
    Wants=network-online.target

    [Service]
    Type=oneshot
    ExecStart=/opt/scripts/wg-heartbeat.sh
    ```

6.  Enable and start the timer:

    ``` bash
    sudo systemctl daemon-reload
    sudo systemctl enable --now wg-heartbeat.timer
    ```

    Verification:

    :   Run the following command to confirm the next trigger is scheduled, and watch Uptime Kuma for 2–3 minutes to verify steady green heartbeats. To test failure alerting, temporarily bring the interface down or stop the timer and confirm Uptime Kuma fires a Down alert after the interval expires.
        ``` bash
        systemctl list-timers wg-heartbeat.timer
        ```
