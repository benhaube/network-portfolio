---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: symbols/folder-tree
title: NFS
subtitle: Network File System
description: Allows remote hosts to mount file systems over a network and interact with those file systems as though they are mounted locally. This enables system administrators to consolidate resources onto centralized servers on the network.
tags:
  - Active
  - Backup
  - File Share
  - Infrastructure
  - Native
  - Network
  - Service
hide:
  - toc
---

![Lucide 'folder-tree' icon](../assets/icons/folder-tree.svg){ width=200 }

# NFS

_Network File System_

[Documentation&ensp;:symbols-files:](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/7/html/storage_administration_guide/ch-nfs){ .md-button .md-button--primary }

---

![ZimaOS Files SMB shares](../assets/screenshots/zimaos-files-smb-light.png#only-light){ width=400 align=right .on-glb }
![ZimaOS Files SMB shares](../assets/screenshots/zimaos-files-smb-dark.png#only-dark){ width=400 align=right .on-glb }

## :symbols-info:&ensp;Overview

Allows remote hosts to mount file systems over a network and interact with those file systems as though they are mounted locally. This enables system administrators to consolidate resources onto centralized servers on the network.

![status badge](https://uptime.rac3r4life.online/api/badge/128/status){ style='vertical-align: middle;' }&ensp;![uptime badge](https://uptime.rac3r4life.online/api/badge/128/uptime){ style='vertical-align: middle;' }&ensp;![release badge](https://img.shields.io/badge/Release-v4.1-0091EC){ style='vertical-align: middle;' }

**Port(s)**

- `2049`
{ .no-bullets }

**URL / Access**

- `192.168.50.4:/media/Quick-Storage`
{ .no-bullets }
- `192.168.50.4:/media/nvme0n1p1`
{ .no-bullets }

**Credentials**

-   [:services-bitwarden:&ensp;Bitwarden](https://vault.bitwarden.com "Bitwarden Web Vault"){ external-link }
{ .no-bullets }
    - SSH keys&ensp;:symbols-move-right:&ensp;"ZimaOS NAS"

## :symbols-package-search:&ensp;Deployment Details

| Host Device                                                          | Method                          | Container Name | Image | Status { data-sort-method="none" }                                                                               | Port(s) |
| :------------------------------------------------------------------- | :------------------------------ | :------------- | :---- | :--------------------------------------------------------------------------------------------------------------- | :------ |
| [:symbols-server-nas:&nbsp;ZimaOS NAS](../02_hardware/zimaos_nas.md) | :symbols-tux:&nbsp;Native Linux | `-`            | `-`   | ![status badge](https://uptime.rac3r4life.online/api/badge/128/status?label=){ style='vertical-align: middle;' } | `2049`  |

---

## :symbols-settings:&ensp;Configuration

!!! zima "ZimaOS&ensp;&ge;&ensp;v1.6.2"

    After upgrading to [ZimaOS v1.6.2](https://github.com/IceWhaleTech/ZimaOS/releases/tag/1.6.2){ external-link } the NFS service needs to be enabled manually with the following commands. All newer versions have the NFS server disabled by default to prevent unwanted file system access.

### :symbols-server:&ensp;Server

#### Enable Service

``` bash linenums="1"
sudo systemctl enable nfs-server
sudo systemctl start nfs-server
```

#### Exports Entry

``` linuxconfig { .mono-title title="/etc/exports" linenums="1" }
--8<-- "exports"
```

1.  Open the `/etc/exports` configuration file in a text editor and add the two lines shown above:

    ``` bash linenums="1"
    sudo nano /etc/exports/
    ```

2.  Save and close the file.
3.  Run one of the following commands to apply the configuration:

    ``` bash linenums="1"
    exportfs -a
    # or 
    systemctl restart nfs-server
    ```

#### Check Status

1.  Run this command to check the status of `nfs-server.service`:

    ``` bash linenums="1"
    systemctl status nfs-server
    ```

    ``` shell-session title="Expected Output" linenums="1"
    ● nfs-server.service - NFS server and services
          Loaded: loaded (/usr/lib/systemd/system/nfs-server.service; enabled; preset: disabled)
         Drop-In: /run/systemd/generator/nfs-server.service.d
                  └─order-with-mounts.conf
          Active: active (exited) since Tue 2026-07-14 10:32:31 EDT; 3 days ago
      Invocation: 081a72bf1f954c7f8ca46a9e92d9a610
            Docs: man:rpc.nfsd(8)
                  man:exportfs(8)
        Main PID: 28634 (code=exited, status=0/SUCCESS)
        Mem peak: 2.3M
             CPU: 19ms
    ```

### :symbols-monitor-smartphone:&ensp;Clients

#### Systemd Unit Files

1.  Systemd `.mount` unit files:

    ``` systemd { .mono-title title="/etc/systemd/system/mnt-storage_server-NVMe.mount" linenums="1" }
    --8<-- "mnt-storage_server-NVMe.mount"
    ```

    ``` systemd { .mono-title title="/etc/systemd/system/mnt-storage_server-Quick_Storage.mount" linenums="1" }
    --8<-- "mnt-storage_server-Quick_Storage.mount"
    ```

2.  Systemd `.automount` unit files:

    ``` systemd { .mono-title title="/etc/systemd/system/mnt-storage_server-NVMe.automount" linenums="1" }
    --8<-- "mnt-storage_server-NVMe.automount"
    ```

    ``` systemd { .mono-title title="/etc/systemd/system/mnt-storage_server-Quick_Storage.automount" linenums="1" }
    --8<-- "mnt-storage_server-Quick_Storage.automount"
    ```

#### Command to Apply

1.  Run the Systemd daemon-reload command to apply the configuration files.

    ``` bash linenums="1"
    sudo systemctl daemon-reload
    ```

2.  Add a shortcut to the `/mnt/storage_server` directory in the "Places" pane in the Dolphin file manager for quick GUI access. The remote file systems will mount automatically when you visit the directory. Running the CLI command, `ls /mnt/storage-server`, will also trigger the auto-mount.
