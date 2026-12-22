---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: services/couchdb
title: CouchDB
subtitle: Obsidian LiveSync
description: Seamless multi-primary syncing database with an intuitive HTTP / JSON API, designed for reliability.
tags:
  - Active
  - Container
  - File Share
  - Remote Access
  - Service
  - Sync
hide:
  - toc
---

![CouchDB Logo](../assets/icons/couchdb.svg){ width=200 }

# CouchDB

_Obsidian LiveSync_

[GitHub&ensp;:brands-github:](https://github.com/apache/couchdb){ .md-button .md-button--primary }&emsp;[Documentation&ensp;:symbols-files:](http://storage-server.internal:5984/_utils/docs/index.html){ .md-button .md-button--primary }

---

![CouchDB Obsidian database](../assets/screenshots/obsidian-couchdb.png){ width=400 align=right .on-glb }

## :symbols-info:&ensp;Overview

Seamless multi-primary syncing database with an intuitive HTTP / JSON API, designed for reliability.

![status badge](https://uptime.rac3r4life.online/api/badge/88/status){ style='vertical-align: middle;' }&ensp;![uptime badge](https://uptime.rac3r4life.online/api/badge/88/uptime){ style='vertical-align: middle;' }&ensp;![release badge](https://img.shields.io/docker/v/_/couchdb/latest?label=Release&color=e42528){ style='vertical-align: middle;' }

**Port(s)**

- `5984`
{ .no-bullets }

**URL / Access**

-   :symbols-monitor-cog:&ensp;Settings Web UI:
{ .no-bullets }
    - <http://storage-server.internal:5984/_utils>
    - <http://storage-server-2.internal:5984/_utils>
-   :symbols-database:&ensp;Database:
{ .no-bullets }
    - <http://storage-server.internal:5984/obsidian-vault>
    - <http://storage-server-2.internal:5984/obsidian-vault>

**Credentials**

-   [:services-bitwarden:&ensp;Bitwarden](https://vault.bitwarden.com "Bitwarden Web Vault"){ external-link }  
{ .no-bullets }
    - Local Network&ensp;:symbols-move-right:&ensp;"CouchDB (admin)"
    - Local Network&ensp;:symbols-move-right:&ensp;"CouchDB (bhaube)"

## :symbols-package-search:&ensp;Deployment Details

| Host Device                                                          | Method                                    | Container Name      | Image            | Status { data-sort-method="none" }                                                                              | Port(s) |
| :------------------------------------------------------------------- | :---------------------------------------- | :------------------ | :--------------- | :-------------------------------------------------------------------------------------------------------------- | :------ |
| [:symbols-server-nas:&nbsp;ZimaOS NAS](../02_hardware/zimaos_nas.md) | :symbols-container:&nbsp;Docker Container | `obsidian-livesync` | `couchdb:latest` | ![status badge](https://uptime.rac3r4life.online/api/badge/88/status?label=){ style='vertical-align: middle;' } | `5984`  |

---

## :symbols-settings:&ensp;Configuration

--8<-- "managed-by-arcane.md"

### :symbols-folder-git-2:&ensp;Data Directories

| Contents            | Path                                                                    |
| :------------------ | :---------------------------------------------------------------------- |
| Docker Compose File | `/media/nvme0n1p1/AppData/dockge/stacks/obsidian-livesync/compose.yaml` |
| CouchDB Data        | `/media/nvme0n1p1/AppData/obsidian-livesync/data/couchdb`               |
| Configuration File  | `/media/nvme0n1p1/AppData/obsidian-livesync/data/local.ini`             |

### :symbols-file-code-corner:&ensp;Docker Compose File

``` yaml { .mono-title title="../AppData/dockge/stacks/obsidian-livesync/compose.yaml" linenums="1" }
--8<-- "code/yaml/couchdb.yml"
```

### :symbols-file-cog:&ensp;Config File

``` ini { .mono-title title="../AppData/obsidian-livesync/data/local.ini" linenums="1" }
--8<-- "code/config/couchdb-local.ini"
```
