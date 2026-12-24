---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: symbols/layers
title: Debian Server
subtitle: Primary DNS Server
description: The primary DNS server in the Technitium cluster. It is a VM hosted on the rack-mounted ZimaOS NAS.
tags:
  - Container Host
  - DNS
  - Hardware
  - Infrastructure
  - Linux
  - Network
  - Server
  - Virtual Machine
hide:
  - toc
---

![Lucide 'layers' icon](../assets/icons/layers.svg){ width=200 }

# Debian Server

_Primary DNS Server_

[Debian Docs&ensp;:brands-debian:](https://www.debian.org/doc/){ .md-button .md-button--primary }&emsp;[KVM Docs&ensp;:symbols-layers:](https://docs.kernel.org/6.0/virt/kvm/index.html){ .md-button .md-button--primary }&emsp;[QEMU Docs&ensp;:services-qemu:](https://www.qemu.org/docs/master/){ .md-button .md-button--primary }

---

![Debian Linux logo](../assets/images/debian-server.png){ width=400 align=right .no-shadow }

## :symbols-info:&ensp;Overview

The primary DNS server in the [Technitium](../03_services/technitium.md#overview){ data-preview } cluster. It is a VM hosted on the rack-mounted [ZimaOS NAS](zimaos_nas.md#device-overview){ data-preview }.

![status badge](https://uptime.rac3r4life.online/api/badge/119/status){ style='vertical-align: middle;' }&ensp;![uptime badge](https://uptime.rac3r4life.online/api/badge/119/uptime){ style='vertical-align: middle;' }&ensp;![debian version badge](https://img.shields.io/debian/v/debian-history/stable?logo=debian&logoColor=A80030&label=Debian%20Linux&color=A80030){ style='vertical-align: middle;' }

**Hostname**

- `debian-vm`
{ .no-bullets }

**FQDN**

- `debian-vm.internal`
{ .no-bullets }

**Hypervisor**

- [:services-zimaos:&ensp;ZimaOS](https://www.zimaspace.com/zimaos "Download ZimaOS"){ external-link } _(KVM / QEMU)_
{ .no-bullets }

**Operating System**

- [:brands-debian:&ensp;Debian Linux](https://www.debian.org/distrib/ "Download Debian"){ external-link }
{ .no-bullets }

**Host Node**

- [:symbols-server-nas:&ensp;ZimaOS NAS](zimaos_nas.md#virtualization){ data-preview }
{ .no-bullets }

**Credentials**

-   [:services-bitwarden:&ensp;Bitwarden](https://vault.bitwarden.com "Bitwarden Web Vault"){ external-link }
{ .no-bullets }
    - Local Network&ensp;:symbols-move-right:&ensp;"server-admin @ debian-vm"
    - SSH keys&ensp;:symbols-move-right:&ensp;"Debian Server"

### :symbols-square-activity:&ensp;Resource Allocation

| vCPU                   | RAM { data-sort-method="filesize" } | Storage { data-sort-method="filesize" } | VDI Location                             |
| :--------------------- | :---------------------------------- | :-------------------------------------- | :--------------------------------------- |
| 2C / 2T _(VT-x, VT-d)_ | 3 GB _(shared LPDDR5)_              | 50 GB _(Virtual Disk Image)_            | `/media/nvme0n1p1/VM/debian-vm/cd175b11` |

## :symbols-network:&ensp;Network Configuration

| Interface | Status { data-sort-method="none" }                                                                                | IP Address { data-sort-method="dotsep" } | MAC Address         | Notes { data-sort-method="none" }                                             |
| :-------- | :---------------------------------------------------------------------------------------------------------------- | :--------------------------------------- | :------------------ | :---------------------------------------------------------------------------- |
| `enp1s0`  | ![enp1s0 status](https://uptime.rac3r4life.online/api/badge/119/status?label=){ style='vertical-align: middle;' } | `192.168.50.6`                           | `52:54:00:28:BB:EA` | :symbols-workflow:&nbsp;Bridged Adapter _(Appears as separate device on LAN)_ |

| Interface | VLAN { data-sort-method="number" } | FQDN                 | DNS Servers { data-sort-method="dotsep" } | Gateway { data-sort-method="dotsep" } |
| :-------- | :--------------------------------- | :------------------- | :---------------------------------------- | :------------------------------------ |
| `enp1s0`  | :symbols-shield:&nbsp;VLAN50       | `debian-vm.internal` | `127.0.0.1`                               | `192.168.50.1`                        |

## :symbols-cloud:&ensp;Services & Containers

### :symbols-tux:&ensp;Native Linux

| Service                                                                | Port(s) { data-sort-method="number" } | Status { data-sort-method="none" }                                                                                   | Role / Notes { data-sort-method="none" }                                                 |
| :--------------------------------------------------------------------- | :-----------------------------------: | :------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------- |
| [:services-glances:&nbsp;Glances](../03_services/glances.md)           |                `61208`                | ![status badge](https://uptime.rac3r4life.online/api/badge/202/status?label=){ style='vertical-align: middle;' }     | A `top` / `htop` alternative for GNU / Linux, BSD, Mac OS and Windows operating systems. |
| [:symbols-square-terminal:&nbsp;SSH](../03_services/ssh.md)            |                 `22`                  | ![SSH status](https://uptime.rac3r4life.online/api/badge/36/status?label=){ style='vertical-align: middle;' }        | Secure encrypted communication between two trusted hosts over an insecure network.       |
| [:services-syncthing-alt:&nbsp;Syncthing](../03_services/syncthing.md) |     `8384`<br>`22000`<br>`21027`      | ![Syncthing status](https://uptime.rac3r4life.online/api/badge/54/status?label=){ style='vertical-align: middle;' }  | Open decentralized file synchronization.                                                 |
| [:services-technitium:&nbsp;Technitium](../03_services/technitium.md)  |        `53`<br>`443`<br>`5380`        | ![Technitium status](https://uptime.rac3r4life.online/api/badge/37/status?label=){ style='vertical-align: middle;' } | An open-source authoritative as well as recursive DNS server.                            |

### :symbols-container:&ensp;Docker Container

| Service                                                                            | Port(s) { data-sort-method="number" } | Status { data-sort-method="none" }                                                                                      | Role / Notes { data-sort-method="none" }                                                             |
| :--------------------------------------------------------------------------------- | :-----------------------------------: | :---------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------- |
| [:services-arcane:&nbsp;Arcane Agent](../03_services/arcane.md)                    |                `3553`                 | ![Authentik status](https://uptime.rac3r4life.online/api/badge/182/status?label=){ style='vertical-align: middle;' }    | Modern Docker management, designed for everyone.                                                     |
| [:services-beszel:&nbsp;Beszel Agent](../03_services/beszel.md)                    |                `45876`                | ![Beszel status](https://uptime.rac3r4life.online/api/badge/71/status?label=){ style='vertical-align: middle;' }        | Agent for Beszel Hub *(hosted on [Pi 4B Server](pi_4b_server.md#docker-container){ data-preview })*. |
| [:services-cloudflare-zero-trust:&nbsp;Cloudflared](../03_services/cloudflared.md) |                `60123`                | ![Cloudflared status](https://uptime.rac3r4life.online/api/badge/99/status?label=){ style='vertical-align: middle;' }   | Secure reverse-proxy tunnel for hosting private services on the public internet.                     |
| [:brands-docker:&nbsp;Docker Proxy](../03_services/docker-proxy.md)                |                `2375`                 | ![Docker Proxy status](https://uptime.rac3r4life.online/api/badge/186/status?label=){ style='vertical-align: middle;' } | Proxy over your Docker socket to restrict which requests it accepts.                                 |
| [:services-dockge:&nbsp;Dockge](../03_services/dockge.md)                          |                `5001`                 | ![Dockge status](https://uptime.rac3r4life.online/api/badge/59/status?label=){ style='vertical-align: middle;' }        | A fancy, easy-to-use and reactive self-hosted Docker `compose.yaml` stack-oriented manager.          |
| [:services-healthchecks:&nbsp;Healthchecks](../03_services/healthchecks.md)        |      `2525`<br>`5432`<br>`8000`       | ![Healthchecks status](https://uptime.rac3r4life.online/api/badge/94/status?label=){ style='vertical-align: middle;' }  | Open-source cron job and background task monitoring service, written in Python & Django.             |

---

## :symbols-sticky-notes:&ensp;Maintenance & Notes

!!! config inline end "Critical Configurations"

    :symbols-refresh-cw-clock:&ensp;**Chrony**

    :    Do not modify NTP settings or enable `systemd-timesyncd`. It has been replaced with `chrony`.

    :symbols-power:&ensp;**Autostart**

    :    The VM is configured to boot automatically when the host server boots.

        ``` bash 
        sudo virsh autostart <vm_name>
        ```

    :symbols-message-square-dot:&ensp;**Notifications**

    :    This server has email & push notifications configured for new SSH sessions and `unattended-upgrades`. See [Setup SSH Login Notification](../linux_tutorials/setup_ssh_login_notification.md) for documentation.

### :symbols-rotate-cw-clock:&ensp;Update Policy

![apt release badge](https://img.shields.io/debian/v/apt/stable?label=apt&color=A80030){ style='vertical-align: middle;' }&ensp;![unattended-upgrades release badge](https://img.shields.io/debian/v/unattended-upgrades/stable?label=unattended-upgrades&color=A80030){ style='vertical-align: middle;' }

The `unattended-upgrades` service is enabled for critical bug fixes and CVE patches to apply automatically. Manual OS updates can be applied with the `apt` package manager. Updates for services using a Docker image can be applied manually with `docker compose` or by using the update utility in [Dockge](../03_services/dockge.md).

#### Manual Updates

To update Debian packages manually with the `apt` package manager use the following command:

``` bash 
sudo apt update && sudo apt upgrade
```

### :symbols-fullscreen:&ensp;Snapshot Policy

Perform external snapshots before making major changes. The backup of the VDI and snapshots are also backed up to the cloud storage provider, [Backblaze B2](https://www.backblaze.com/cloud-storage){ external-link }, to maintain the [3-2-1 Backup Strategy](../01_infrastructure/disaster_recovery_plan.md#backup-strategy).

### :symbols-refresh-ccw-dot:&ensp;Recovery

If the VM is corrupted there are external snapshots to roll back to. Also, on the main storage pool on the [ZimaOS NAS](zimaos_nas.md#data){ data-preview } in the `/media/Quick_Storage/Backup/virsh-backups` directory there is a backup disk image and XML settings file.

### :symbols-broom-sparkles:&ensp;Docker Cleanup

Over time the Docker container management system builds up a lot of stale data which can fill up the system drive. This data includes temporary cache, unused containers, dangling volumes, and old or outdated images. To keep the Docker system from accumulating too much unwanted data we have written a script to perform a Docker system cleanup, and the script is automated using Systemd unit files. The `docker-cleanup.sh` script will run weekly on Mondays at 10:00 UTC. Built into the script is a push notification sent through the [Gotify](../03_services/gotify.md) server to report cleanup success or failure as well as how much data was removed.

1.  Place the `docker-cleanup.sh` Bash script in the `/opt/scripts` directory.

    ``` bash { .mono-title title="/opt/scripts/docker-cleanup.sh" hl_lines="3 4" }
    --8<-- "docker-cleanup_debian-vm.sh"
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

--8<-- "nerd-fonts.md"

### :symbols-rocket:&ensp;Starship Terminal Prompt

![release badge](https://img.shields.io/github/v/release/starship/starship?label=Starship&color=%23E71467){ style="vertical-align: middle;" }

The Starship terminal prompt is a cross-platform, cross-shell application that replaces the standard shell prompt on your Android, BSD, Windows, Linux, or MacOS computer. It is compatible with Bash, Cmd, Elvish, Fish, Ion, Nutshell, Powershell, Tcsh, Xonsh, and Zsh.

[Starship&ensp;:brands-github:](https://github.com/starship/starship){ .md-button }

#### Install

1.  Install the latest Starship version:

    ``` bash 
    curl -sS https://starship.rs/install.sh | sh
    ```

2.  Add init script to shell's config file:

    ``` bash 
    eval "$(starship init bash)"
    ```

3.  Place the custom config file in the `~/.config` directory:

    ``` toml { .mono-title title="~/.config/starship.toml" }
    --8<-- "starship-debian-vm.toml"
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
    ExecStart=/opt/scripts/starship-install.sh -f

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

![Fastfetch login preset on Debian Server](../assets/screenshots/fastfetch-debian-vm-light.png#only-light){ .on-glb width=375 align=right }
![Fastfetch login preset on Debian Server](../assets/screenshots/fastfetch-debian-vm-dark.png#only-dark){ .on-glb width=375 align=right }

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

#### Fastfetch Preset File

``` json { .mono-title title="/usr/share/fastfetch/presets/login.jsonc" }
--8<-- "fastfetch-login-debian-vm.jsonc"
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
