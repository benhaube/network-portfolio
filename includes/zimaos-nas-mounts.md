<!-- 
Copyright (c) 2026 Benjamin Haube
SPDX-License-Identifier: ISC
-->

### :symbols-folder-tree:&ensp;ZimaOS NAS Mounts

On 2026/02/09 we implemented a protocol change from SMB to NFS for remote file system mounts due to slow transfers for small files _(e.g., photos / code)_. Other benefits from the switch to NFS include full compatibility for file ownership and permissions and compatibility for sym-links.

The `rsync` command in the backup script has been modified to reflect this change. This change only applies to PCs using the **Linux OS**. The Windows and Android clients still utilize SMB with multi-chanel enabled. See the ["Clients"](../03_services/nfs.md#clients) section on the NFS service documentation page for the Systemd unit files and configuration details.
