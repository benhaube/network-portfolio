---
icon: symbols/pc-case
title: Ben's Workstation
subtitle: High-Performance Desktop PC
description: Ben's main workstation PC located at his desk in the office upstairs.
tags:
  - Desk
  - Desktop
  - Hardware
  - Linux
  - Office
  - PC 
  - Virtual Host
hide:
  - toc
---

![Lucide 'monitor-pc' icon](../assets/icons/monitor-pc.svg){ width=200 }

# Ben's Workstation

_High-Performance Desktop PC_

[Fedora Docs&ensp;:brands-fedora:](https://docs.fedoraproject.org//en-US/docs/){ .md-button .md-button--primary }&emsp;[User Manual&ensp;:symbols-notebook-text:](../assets/manuals/ASUS_B550-PLUS_User_Manual.pdf){ .md-button .md-button--primary }&emsp;[UEFI Manual&ensp;:symbols-notebook-text:](../assets/manuals/ASUS_B550_Series_UEFI_Manual.pdf){ .md-button .md-button--primary }

---

![Bens Workstation — Corsair 4000D Airflow PC case](../assets/images/bens_desktop.png){ width=400 align=right .no-shadow }

## :symbols-info:&ensp;Device Overview

Ben's main workstation PC located at his desk in the office upstairs. Connected to the local network through the [TP-Link Switch](tp-link_switch.md#physical-overview){ data-preview }.

![status badge](https://uptime.rac3r4life.online/api/badge/160/status)&ensp;![uptime badge](https://uptime.rac3r4life.online/api/badge/160/uptime)&ensp;![Fedora release version](https://img.shields.io/fedora/v/fedora-release/f45?label=Fedora&color=51A2DA)

**Hostname**

- `bens-workstation`
{ .no-bullets }

**FQDN**

- `bens-workstation.internal`
{ .no-bullets }

**OS / Firmware**

- [:brands-fedora:&ensp;Fedora Linux](https://fedoraproject.org/kde/ "Download Fedora (KDE Plasma)"){ external-link }
{ .no-bullets }

**Credentials**

-   [:services-bitwarden:&ensp;Bitwarden](https://vault.bitwarden.com "Bitwarden Web Vault"){ external-link }
{ .no-bullets }
    - Local Network&ensp;:symbols-move-right:&ensp;"bhaube @ bens-workstation"
    - SSH Keys&ensp;:symbols-move-right:&ensp;"Ben's-Workstation (bhaube)"

### :symbols-brick-wall-shield:&ensp;Device Security

**Firmware**

- IOMMU
{ .no-bullets }
- Linux kernel lockdown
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

- :symbols-arrow-right-left-lock:&nbsp;Linux swap encryption
{ .no-bullets }
- :symbols-hard-drive-lock:&nbsp;LUKS2 drive encryption
{ .no-bullets }
- :symbols-key-fido2:&nbsp;FIDO2-based MFA for local user  
{ .no-bullets }

### :symbols-map-pin:&ensp;Location

- <!-- material/tags { include: [Office, Desk] } -->
{ .no-bullets }

### :symbols-circuit-board:&ensp;Core Specs

| CPU                                           | Cores / Threads | CPU Freq. | RAM                     | GPU                                | GPU Freq. | VRAM       |
| :-------------------------------------------- | :-------------- | :-------- | :---------------------- | :--------------------------------- | :-------- | :--------- |
| :brands-amd:&nbsp;Ryzen(r) 7 5800X _(x86-64)_ | 8C / 16T        | 4.7 GHz   | 32 GB DDR4 _(3600 MHz)_ | :brands-amd:&nbsp;Radeon(r) 6600XT | 2581 MHz  | 8 GB GDDR6 |

## :symbols-network:&ensp;Network Configuration

| Interface | Status { data-sort-method="none" }                                                                                | IP Address { data-sort-method="dotsep" } | MAC Address         | Connected To                                                                                         |
| :-------- | :---------------------------------------------------------------------------------------------------------------- | :--------------------------------------- | :------------------ | :--------------------------------------------------------------------------------------------------- |
| `enp7s0`  | ![enp7s0 status](https://uptime.rac3r4life.online/api/badge/160/status?label=){ style='vertical-align: middle;' } | `192.168.50.10`                          | `3C:7C:3F:0D:A9:CD` | [:symbols-ethernet-port:&nbsp;TP-Link Switch](tp-link_switch.md#port-map){ data-preview } _(Port 1)_ |
| `wlp6s0`  | ![wlp6s0 status](https://uptime.rac3r4life.online/api/badge/162/status?label=){ style='vertical-align: middle;' } | `192.168.50.11`                          | `F2:1E:02:CD:11:10` | [:symbols-wifi-lock:&nbsp;Home](asus_rt-be92u.md#wi-fi-networks){ data-preview } _(VLAN50)_          |

| Interface | VLAN { data-sort-method="number" } | FQDN                        | DNS Servers { data-sort-method="dotsep" } | Gateway { data-sort-method="dotsep" } |
| :-------- | :--------------------------------- | :-------------------------- | :---------------------------------------- | :------------------------------------ |
| `enp7s0`  | :symbols-shield:&nbsp;VLAN50       | `bens-workstation.internal` | `192.168.50.6` `192.168.50.2`             | `192.168.50.1`                        |
| `wlp6s0`  | :symbols-shield:&nbsp;VLAN50       | `-`                         | `192.168.50.6` `192.168.50.2`             | `192.168.50.1`                        |

## :symbols-folder-tree:&ensp;Storage & Mounts

### :symbols-hard-drive:&ensp;Internal Drive(s)

| Mount Point    | Drive Type | Drive Capacity { data-sort-method="filesize" } | Device Path                 | File System | Encryption                           |
| :------------- | :--------- | :--------------------------------------------- | :-------------------------- | :---------- | :----------------------------------- |
| `/`, `/home`   | NVMe SSD   | 929 GB                                         | `/dev/dm-0`                 | `btrfs`     | :symbols-hard-drive-lock:&nbsp;LUKS2 |
| `/mnt/1TB_HDD` | SATA HDD   | 1 TB                                           | `/dev/mapper/1TB_HDD_crypt` | `btrfs`     | :symbols-hard-drive-lock:&nbsp;LUKS2 |

### :symbols-usb:&ensp;External / Attached

| Mount Point                         | Drive Type    | Drive Capacity { data-sort-method="filesize" } | Device Path                         | File System      | Encryption                           |
| :---------------------------------- | :------------ | :--------------------------------------------- | :---------------------------------- | :--------------- | :----------------------------------- |
| `/run/media/bhaube/External_SSD`    | NVMe SSD      | 916 GB                                         | `/dev/dm-2`                         | `ext4`           | :symbols-hard-drive-lock:&nbsp;LUKS2 |
| `/home/bhaube/Encrypted-Documents`  | Encrypted Dir | 929 GB                                         | `/home/bhaube/.cipher`              | `fuse.gocryptfs` | :symbols-folder-lock:&nbsp;gocryptfs |
| `/home/bhaube/Google-Drive`         | Cloud Storage | 2 TB                                           | `-`                                 | `fuse.rclone`    | -                                    |
| `/mnt/storage_server/Quick_Storage` | NFS           | 1.9 TB                                         | `192.168.50.4:/media/Quick-Storage` | `nfs4`           | -                                    |
| `/mnt/storage_server/NVMe`          | NFS           | 234 GB                                         | `192.168.50.4:/media/nvme0n1p1`     | `nfs4`           | -                                    |

## :symbols-cloud:&ensp;Services & Containers

### :symbols-layers:&ensp;Virtualization

| OS                                                                        | Virtual NIC | Virtual Disk Image    | Role / Notes { data-sort-method="none" }                              |
| :------------------------------------------------------------------------ | :---------- | :-------------------- | :-------------------------------------------------------------------- |
| [:services-fedora-coreos:&nbsp;CoreOS](https://fedoraproject.org/coreos/) | NAT         | `fedora-coreos.qcow2` | Learning and experimenting with Fedora's immutable server OS          |
| [:services-kali:&nbsp;Kali Linux](https://kali.org)                       | NAT         | `kali-linux.qcow2`    | Network security and penetration testing tools.                       |
| [:brands-microsoft:&nbsp;Windows 11](https://microsoft.com/windows)       | NAT         | `Windows-11.qcow2`    | Windows environment to run Windows software that won't run with WINE. |

### :symbols-tux:&ensp;Native Linux

| Service                                                                | Port(s) { data-sort-method="number" } | Status                                                                                                                | Role / Notes { data-sort-method="none" }                                                             |
| :--------------------------------------------------------------------- | :-----------------------------------: | :-------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------- |
| [:services-beszel:&nbsp;Beszel Agent](../03_services/beszel.md)        |                `45876`                | ![Beszel Agent status](https://uptime.rac3r4life.online/api/badge/1/status?label=){ style='vertical-align: middle;' } | Agent for Beszel Hub *(hosted on [Pi 4B Server](pi_4b_server.md#docker-container){ data-preview })*. |
| [:symbols-screen-share:&nbsp;RDP](../03_services/rdp.md)               |                `3389`                 | ![RDP status](https://uptime.rac3r4life.online/api/badge/196/status?label=){ style='vertical-align: middle;' }        | Remote desktop protocol for accessing the desktop over the local network.                            |
| [:symbols-square-terminal:&nbsp;SSH](../03_services/ssh.md)            |                 `22`                  | ![SSH status](https://uptime.rac3r4life.online/api/badge/194/status?label=){ style='vertical-align: middle;' }        | For VSCodium remote access from [Ben's Laptop](bens_laptop.md).                                      |
| [:services-syncthing-alt:&nbsp;Syncthing](../03_services/syncthing.md) |     `8384`<br>`22000`<br>`21027`      | ![Syncthing status](https://uptime.rac3r4life.online/api/badge/199/status?label=){ style='vertical-align: middle;' }  | Open decentralized file synchronization.                                                             |

---

## :symbols-sticky-notes:&ensp;Maintenance & Notes

--8<-- "critical-conf-ben-pc.md"

### :symbols-rotate-cw-clock:&ensp;Update Process

#### Automatic Updates

Automatic offline updates for OS packages and firmware are enabled through the KDE Plasma desktop environment, and will be applied weekly. When OS updates need to reboot the system, a notification will appear in the system tray. Flatpak applications will also update automatically through KDE Discover, and they do not require a system reboot. To perform manual updates for the OS packages, firmware, and Flatpak applications you can use the CLI.

#### Manual Updates

To update Fedora RPM packages manually with the CLI run the following commands:

``` bash linenums="1"
sudo dnf upgrade -y --refresh --offline
sudo dnf offline reboot -y
```

To update firmware manually with the CLI run the following commands:

``` bash linenums="1"
sudo fwupdmgr get-updates
sudo fwupdmgr update
```

To update Flatpak apps manually with the CLI run the following command:

``` bash linenums="1"
flatpak update -y
```

#### DNF Btrfs Snapshots

Fedora uses the Btrfs filesystem by default, and one of the great features of Btrfs is snapshots. Snapshots make it very easy to roll back a bad update that causes breakages, however, they are not configured by default. Additional packages and configurations are required to get them working.

!!! warning

    Do not use the `snapper rollback` command on a default Fedora installation. Fedora's volume layout differs from openSUSE, and running that command can break your boot configuration permanently. You must restore snapshots manually via Btrfs commands or Btrfs Assistant.

1.  Install Snapper, Btrfs-Assistant, and dependencies.

    ``` bash
    sudo dnf install snapper btrfs-assistant libdnf5-plugin-actions
    ```

2.  Create the Snapper `root` configuration.

    ``` bash
    sudo snapper -c root create-config /
    sudo restorecon -Rv /.snapshots  # (1)!
    ```

    1. Without the `restorecon` command, SELinux will silently block Snapper from functioning.

3.  Open Btrfs Assistant, select the **"Snapper Settings"** tab, and configure the snapshots timeline and cleanup as shown in the screenshot. When complete, click the **"Save"** button to save the configuration and the **"Apply Systemd changes"** button to enable the Systemd unit files.

    ![Btrfs Assistant Snapper Settings](../assets/screenshots/btrfs-assistant-settings-light.png#only-light){ width=400 .on-glb }
    ![Btrfs Assistant Snapper Settings](../assets/screenshots/btrfs-assistant-settings-dark.png#only-dark){ width=400 .on-glb }

4.  Select the **"Btrfs maintenance"** tab, enable **Balance** and **Scrub** on all volumes, and **Defrag** only on `/mnt/1TB_HDD`, then click the **"Apply"** button.

    ![Btrfs Assistant Maintenance Settings](../assets/screenshots/btrfs-assistant-maintenance-light.png#only-light){ width=400 .on-glb }
    ![Btrfs Assistant Maintenance Settings](../assets/screenshots/btrfs-assistant-maintenance-dark.png#only-dark){ width=400 .on-glb }

5.  Create the Snapper action hook file that tells DNF5 to hook into Snapper immediately before and after a transaction, then paste in the following configuration.

    ``` bash 
    sudo nano /etc/dnf/libdnf5-plugins/actions.d/snapper.actions
    ```

    ``` bash { .mono-title title="/etc/dnf/libdnf5-plugins/actions.d/snapper.actions" }
    # Get the dnf command description
    pre_transaction::::/usr/bin/sh -c echo\ "tmp.cmd=$(ps\ -o\ command\ --no-headers\ -p\ '${pid}')"

    # Create the pre-snapshot and store its ID in a temporary variable
    pre_transaction::::/usr/bin/sh -c echo\ "tmp.snapper_pre_number=$(snapper\ create\ -c\ root\ -t\ pre\ -p\ -d\ '${tmp.cmd}')"

    # If the pre-snapshot exists, create the post-snapshot referencing the pre-snapshot ID, then clear variables
    post_transaction::::/usr/bin/sh -c [\ -n\ "${tmp.snapper_pre_number}"\ ]\ &&\ snapper\ create\ -c\ root\ -t\ post\ --pre-number\ "${tmp.snapper_pre_number}"\ -d\ "${tmp.cmd}"\ ;\ echo\ tmp.snapper_pre_number\ ;\ echo\ tmp.cmd
    ```

6.  Now that the hook is in place, run a small transaction to test it. Run the following commands to install a package and check the snapshot list.

    ``` bash
    # Install the `tree` package
    sudo dnf install tree

    # Check the snapshots list
    sudo snapper ls 
    ```

    You should see the paired `pre` and `post` snapshots at the bottom of your list, with the exact DNF command you just ran logged in the description column.

    ``` text title="Example"
      # │ Type   │ Pre # │ Date                            │ User │ Cleanup  │ Description                            │ Userdata
    ────┼────────┼───────┼─────────────────────────────────┼──────┼──────────┼────────────────────────────────────────┼─────────
    1   │ pre    │       │ Sun 08 Nov 2026 10:24:13 AM EST │ root │ root     │ dnf install tree                       │
    2   │ post   │   1   │ Sun 08 Nov 2026 10:24:14 AM EST │ root │ root     │ dnf install tree                       │
    ```

### :symbols-cloud-upload:&ensp;Backup Policy

![Desktop Backup status badge](https://healthchecks.rac3r4life.online/b/3/2c8cbfbb-d73e-4a88-8520-8039e22116cc.svg){ style="vertical-align: middle;" }

The `/home` directory backed up every weekday at **23:00 UTC** to [ZimaOS NAS](zimaos_nas.md#data){ data-preview } with a custom [backup script](#backup-script) triggered by Systemd. With the `Persistent=true` value set in the Systemd `*.timer` unit file, the backup script will run the next time the system is running if the system is powered off or sleeping at the scheduled backup time. Backups of the user files stored on the **ZimaOS NAS** are then backed up to the cloud storage provider, [Backblaze B2](https://www.backblaze.com/cloud-storage){ external-link }, to maintain the [3-2-1 Backup Strategy](../01_infrastructure/disaster_recovery_plan.md#backup-strategy).

!!! tip

    See ["ZimaOS NAS Mounts"](#zimaos-nas-mounts) for NFS auto-mount client configuration documentation.

#### Backup Script

1.  Place `home-bkp-nas.sh` in the `~/.local/bin` directory.

    ``` bash { .mono-title title="~/.local/bin/home-bkp-nas.sh" linenums="1" hl_lines="6 12 13 43" }
    --8<-- "home-bkp-nas.sh"
    ```

    1. `DEST_DIR` is set automatically using the variable, `HOSTNAME`.
    2. Replace the `GOTIFY_TOKEN` and `GOTIFY_URL` variables with your actual Gotify App token and URL.

2.  Place `.bkp-exclude-nas` in the home _(`~/`)_ directory.

    ``` kconfig { .mono-title title="~/.bkp-exclude-nas" linenums="1" }
    --8<-- "bkp-exclude-nas"
    ```

3.  Run the command `#!bash mkdir -p ~/.var/log` to create the log directory.
4.  Run the command `#!bash touch ~/.var/log/backup_log.log` to create the empty log file.
5.  Place `home-backup` in the `/etc/logrotate.d/` directory.

    ``` nginx { .mono-title title="/etc/logrotate.d/home-backup" linenums="1" }
    --8<-- "logrotate-home-backup"
    ```

6.  Place `home-bkp-nas.timer` and `home-bkp-nas.service` in the `~/.config/systemd/user/` directory.

    ``` systemd { .mono-title title="~/.config/systemd/user/home-bkp-nas.timer" linenums="1" }
    --8<-- "home-bkp-nas.timer"
    ```

    ``` systemd { .mono-title title="~/.config/systemd/user/home-bkp-nas.service" linenums="1" }
    --8<-- "home-bkp-nas.service"
    ```

7.  Run the following commands to reload the systemd daemons and enable the timer:

    ``` bash linenums="1"
    systemctl --user daemon-reload
    systemctl --user enable home-bkp-nas.timer
    ```

--8<-- "wake-on-lan.md"

### :brands-node-js:&ensp;Setup Node.js

![Fedora package](https://img.shields.io/fedora/v/nodejs?label=Release&color=%2351A2DA){ style="vertical-align: middle;" }

[Node.js](https://nodejs.org/en){ external-link } is a free, open-source, cross-platform JavaScript runtime environment that lets developers create servers, web apps, command line tools and scripts. Starting from Fedora 24, `npm` is a part of the Node.js package and does not need to be installed separately.

#### Install

1.  Run this command to install the V8 Javascript Engine, Node.js runtime, `npm` package manager, and their dependencies:

    ``` bash
    sudo dnf install nodejs
    ```

#### Setup Global Directory

1.  Create a directory for global installations inside your home directory:

    ``` bash
    mkdir ~/.npm-global
    ```

2.  Set the new directory path for npm:

    ``` bash
    npm config set prefix '~/.npm-global'
    ```

3.  Add the new directory's bin folder to your PATH by appending it to your `~/.bashrc.d/env` file, then apply the changes to your current session:

    ``` bash
    echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc.d/env
    source ~/.bashrc
    ```

### :symbols-message-square-dot:&ensp;Push Notifications

To receive push notifications from the self-hosted [Gotify](../03_services/gotify.md) server there is a lightweight, Python powered Systemd service available that uses the [Dunst](https://dunst-project.org/){external-link} notification daemon to integrate with the KDE Plasma desktop environment. No native RPM package exists, so we need to clone the GitHub code repository an and build it from source.

[Gotify-Dunst&ensp;:brands-github:](https://github.com/ztpnk/gotify-dunst){ .md-button }

#### Features

- Receive notifications via WebSocket
- Display notifications with Dunst _(notify-send)_
- Notification priority adopted from Gotify
- Automatically fetch application icons

#### Installation

1.  Install the required dependencies using the `dnf` package manager.

    ``` bash
    sudo dnf install -y git make libnotify python3-websocket-client
    ```

2.  Clone the GitHub code repository.

    ``` bash
    git clone git@github.com:ztpnk/gotify-dunst.git
    cd gotify-dunst/
    ```

3.  Compile and install the service.

    ``` bash
    sudo make install
    ```

4.  Copy the configuration file, `gotify-dunst.conf`, to the configuration directory, then enter the Gotify server address and client token.

    ``` bash
    cp gotify-dunst.conf ~/.config/gotify-dunst/
    nano ~/.config/gotify-dunst/gotify-dunst.conf
    ```

    ``` cfg title="Example"
    [server]
    ssl=true
    domain=push.example.com
    token=C2Un.92TZBzsukg
    ```

5.  Enable the Systemd service.

    ``` bash
    systemctl --user enable --now gotify-dunst.service
    ```

### :symbols-square-terminal:&ensp;SSH Client

#### Bitwarden Key Agent

Bitwarden is utilized to securely store SSH keys. To enable the agent you need to install the Bitwarden desktop application and edit the `.bashrc` file. See ["Bitwarden SSH Key Agent"](../03_services/ssh.md#bitwarden-ssh-key-agent) for documentation.

#### Config File

Key-based authentication is enabled for [SSH](../03_services/ssh.md#credentials){ data-preview } sessions on all servers on the network, and password authentication is disabled. To avoid getting the error, `too many authentication attempts`, when attempting to log in; the servers need to be added to a configuration file in the `~/.ssh` directory. See ["SSH Config File"](../03_services/ssh.md#ssh-config-file_1) for documentation.  

### :symbols-folder-tree:&ensp;ZimaOS NAS Mounts

On 2026/02/09 we implemented a protocol change from SMB to NFS for remote file system mounts due to slow transfers for small files _(e.g., photos / code)_. Other benefits from the switch to NFS include full compatibility for file ownership and permissions and compatibility for sym-links.

The `rsync` command in the backup script has been modified to reflect this change. This change only applies to PCs using the **Linux OS**. The Windows and Android clients still utilize SMB with multi-chanel enabled. See the ["Clients"](../03_services/nfs.md#clients) section on the NFS service documentation page for the Systemd unit files and configuration details.

### :symbols-folder-key:&ensp;Encrypted-Documents

1.  Open `kdewallet`, create a folder named `Passwords`, create an entry called `gocryptfspass`, and type in the password.
2.  Place the `.desktop` file in the `~/.config/autostart` directory.

    ``` desktop { .mono-title title="~/.config/autostart/mount-gocryptfs.desktop" linenums="1" }
    --8<-- "mount-gocryptfs.desktop"
    ```

### :brands-google-drive:&ensp;Google Drive Mount

1.  Place the`rclone.conf` file in the `~/.config/rclone` directory.

    ``` ini { .mono-title title="~/.config/rclone/rclone.conf" linenums="1" }
    --8<-- "code/config/rclone-gdrive.conf"
    ```

2.  Place the `.desktop` file in the `~/.config/autostart` directory.

    ``` desktop { .mono-title title="~/.config/autostart/mount-rclone.desktop" linenums="1" }
    --8<-- "mount-rclone.desktop"
    ```

--8<-- "nerd-fonts.md"

### :symbols-rocket:&ensp;Starship Terminal Prompt

![release badge](https://img.shields.io/github/v/release/starship/starship?label=Release&color=%23E71467){ style="vertical-align: middle;" }

The Starship terminal prompt is a cross-platform, cross-shell application that replaces the standard shell prompt on your Android, BSD, Windows, Linux, or MacOS computer. It is compatible with Bash, Cmd, Elvish, Fish, Ion, Nutshell, Powershell, Tcsh, Xonsh, and Zsh.

[Starship&ensp;:brands-github:](https://github.com/starship/starship){ .md-button }

1.  Add the [Terra](https://terrapkg.com/){ external-link } RPM package repository:

    !!! note

        The below command uses `--nogpgcheck` because it must fetch the package repo from the origin server. Once the keys are installed all further packages installed from Terra will be verified against the key. If preferable, you can download and inspect the RPMs yourself first.

    ``` bash linenums="1"
    sudo dnf install --nogpgcheck --repofrompath 'terra,https://repos.fyralabs.com/terra$releasever' terra-release terra-gpg-keys
    ```

2.  Install the latest version of Starship:

    ``` bash
    sudo dnf makecache --refresh
    sudo dnf install starship
    ```

3.  Add init script to shell's config file:

    ``` bash linenums="1"
    eval "$(starship init bash)"
    ```

4.  Place the custom config file in the `~/.config` directory:

    ``` toml { .mono-title title="~/.config/starship.toml" linenums="1" }
    --8<-- "starship-desktop.toml"
    ```

### :symbols-log-in:&ensp;Fastfetch Login Preset

![Fastfetch login preset on Ben's Desktop PC](../assets/screenshots/fastfetch-bens-workstation-light.png#only-light){ .on-glb width=400 align=right }
![Fastfetch login preset on Ben's Desktop PC](../assets/screenshots/fastfetch-bens-workstation-dark.png#only-dark){ .on-glb width=400 align=right }

![release badge](https://img.shields.io/fedora/v/fastfetch?label=Release&color=0172B1){ style="vertical-align: middle;" }

The Fastfetch Login Preset prints a customized Fastfetch output that shows relevant information every time a new terminal session is started. All variants of the preset are hosted in a code repository on GitHub.

[Fastfetch Presets&ensp;:brands-github:](https://github.com/benhaube/fastfetch-login-preset){ .md-button }

#### Install & Configure

1.  Install Fastfetch:

    ``` bash linenums="1"
    sudo dnf upgrade
    sudo dnf install fastfetch
    ```

2.  Copy the `login.jsonc` preset file into the presets directory:

    ``` bash linenums="1"
    sudo cp login.jsonc /usr/share/fastfetch/presets
    ```

3.  Add the `fastfetch` command to the `~/.bashrc.d/env` file:

    ``` bash linenums="1"
    echo "" && fastfetch -c login
    ```

#### Fastfetch Preset File

``` json { .mono-title title="/usr/share/fastfetch/presets/login.jsonc" linenums="1" }
--8<-- "fastfetch-login-desktop.jsonc"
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

### :brands-antigravity:&ensp;Google Antigravity

![release badge](https://img.shields.io/github/v/release/google-antigravity/antigravity-cli?label=Release){ style="vertical-align: middle;" }

Google publishes official Linux binaries for both Antigravity apps as standalone archives without native package repositories. This repository packages them into standard RPM and DEB packages and provides an interactive installer for the complete suite. Unlike basic community scripts that download Google tarballs and manually unpack them into `/opt` without package manager integration.

[Antigravity for Linux&ensp;:brands-github:](https://github.com/x3m-industries/antigravity-packages){ .md-button }

#### Install Antigravity

1.  Add the RPM repository file to `/etc/yum.repos.d/`:

    ``` bash
    sudo curl -fsSL https://x3m-industries.github.io/antigravity-packages/rpm/antigravity.repo -o /etc/yum.repos.d/antigravity.repo
    ```

2.  Rebuild DNF package cache:

    ``` bash
    sudo dnf makecache --refresh
    ```

3.  Install Antigravity IDE & Hub via DNF:

    ``` bash
    sudo dnf install antigravity-ide antigravity
    ```

4.  Update anytime:

    ``` bash
    sudo dnf update antigravity-ide antigravity
    ```

#### Install Antigravity-CLI

1.  Download and run the Antigravity-CLI install script to install the native `agy` binary into the `~/.local/bin` directory:

    ``` bash
    curl -fsSL https://antigravity.google/cli/install.sh | bash
    ```

    !!! note

        Since the Antigravity-CLI binary is installed in the user-space _(`~/.local/bin`)_, the install script does not require superuser privileges. The same is true for updates with the built-in updater. The install script will automatically add `~/.local/bin` to the `$PATH`.

2.  Open a new shell and run the following command to confirm the installation was successful:

    ``` bash
    which agy && agy --version
    ```

    ``` shell-session { title="Example Output" }
    username@hostname:~$ which agy && agy --version
    ~/.local/bin/agy
    1.5.23
    ```

##### CLI Usage

``` bash
# Update antigravity-cli binary
agy update

# Launch interactive terminal session
agy

# Launch in a specific project directory
agy --add-dir ./my-project

# Run a prompt non-interactively
agy -p "Review this file for potential memory leaks"
```

#### Maintenance & Verification

The table below shows each individual component of Antigravity, the path to their binaries, how the binaries are managed, and what methods are used to update them.

| Component         | Binary Path                | Managed By                 | Update Method                           |
| :---------------- | :------------------------- | :------------------------- | :-------------------------------------- |
| `antigravity`     | `/usr/bin/antigravity`     | DNF _(`antigravity.repo`)_ | `sudo dnf upgrade` / `topgrade`         |
| `antigravity-ide` | `/usr/bin/antigravity-ide` | DNF _(`antigravity.repo`)_ | `sudo dnf upgrade` / `topgrade`         |
| `agy`             | `~/.local/bin/agy`         | Standalone binary          | `agy update` / auto-update / `topgrade` |

### :brands-firefoxbrowser:&ensp;Mozilla Firefox

![release badge](https://img.shields.io/flathub/v/org.mozilla.firefox?label=Release&color=FF7139){ style="vertical-align: middle;" }

Fedora Linux comes with Firefox installed and set as the default web browser, however, the RPM package from the Fedora package repository is built and packaged by the Fedora team, and it includes modifications to the source code. Instead of using Fedora's version of Firefox we add the official [Mozilla RPM](https://support.mozilla.org/en-US/kb/install-firefox-linux#w_install-firefox-rpm-package-for-fedora-based-rhel-and-its-derivations-recommended){ external-link } package repository, and replace the Firefox package with the official package from Mozilla.

[Firefox on Linux&ensp;:brands-mozilla:](https://support.mozilla.org/en-US/kb/install-firefox-linux#w_install-firefox-deb-package-for-debian-based-distributions){ .md-button }

#### Add Repo & Install

1.  Add Firefox RPM repository through the dnf5 package manager:

    ``` bash
    sudo dnf config-manager addrepo --id=mozilla \
    --set=baseurl=https://packages.mozilla.org/rpm/firefox \
    --set=gpgkey=https://packages.mozilla.org/rpm/firefox/signing-key.gpg \
    --set=gpgcheck=1 --set=repo_gpgcheck=0 --set=priority=10
    ```

2.  Rebuild DNF package cache:

    ``` bash
    sudo dnf makecache --refresh
    ```

3.  Replace Firefox from the Fedora repository with the Mozilla version:

    ``` bash
    sudo dnf swap firefox firefox --from-repo=mozilla --allowerasing
    ```

### :symbols-rotate-cw-clock:&ensp;Topgrade

![release badge](https://img.shields.io/github/v/release/topgrade-rs/topgrade?label=Release){ style="vertical-align: middle;" }

Keeping your system up-to-date usually involves invoking multiple package managers. This results in big, non-portable shell one-liners saved in your shell. To remedy this, Topgrade detects which tools you use and runs the appropriate commands to update them.

[Topgrade&ensp;:brands-github:](https://github.com/topgrade-rs/topgrade){ .md-button }

1.  Add the [Terra](https://terrapkg.com/){ external-link } RPM package repository:

    !!! note

        The below command uses `--nogpgcheck` because it must fetch the package repo from the origin server. Once the keys are installed all further packages installed from Terra will be verified against the key. If preferable, you can download and inspect the RPMs yourself first.

    ``` bash linenums="1"
    sudo dnf install --nogpgcheck --repofrompath 'terra,https://repos.fyralabs.com/terra$releasever' terra-release terra-gpg-keys
    ```

2.  Install the latest version of Topgrade:

    ``` bash
    sudo dnf install topgrade
    ```

3.  Run the `topgrade` command to test the upgrade functionality:

    ``` bash
    topgrade
    ```

    !!! note

        You do not need to run the `topgrade` command with `sudo`. Topgrade will ask for superuser privileges when it needs them.

        If Topgrade runs into an issue while updating packages from a certain package manager _(e.g., `npm` or `pipx`)_ it will print the error and the appropriate fix. At the end of the Topgrade update process it shows a summary with each package manager and its update results.

        ``` shell-session { title="Example" }
        ── 10:14:35 - Summary ──────────────────────────────────────────────────────────
        System update: OK
        config-update: OK
        toolbx: OK
        Firmware: OK
        Flatpak: OK
        Gear Lever: OK
        cargo: OK
        pipx: OK
        VSCodium extensions: OK
        pip3: OK
        tldr: OK
        npm: OK
        Containers: OK
        Certbot: OK
        uv: OK
        Antigravity CLI: OK
        ```
