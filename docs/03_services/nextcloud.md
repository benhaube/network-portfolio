---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: services/nextcloud
title: Nextcloud
subtitle: Private Cloud
description: Self-hosted cloud storage and collaboration platform.
status: deprecated
tags:
  - Container
  - Deprecated
  - File Share
  - Service
  - Sync
hide:
  - toc
---

![Nextcloud Icon](../assets/icons/nextcloud.svg){ width=200 }

# Nextcloud

_Private Cloud_

[GitHub&ensp;:brands-github:](https://github.com/nextcloud){ .md-button .md-button--primary }&emsp;[Documentation&ensp;:symbols-files:](https://docs.nextcloud.com/){ .md-button .md-button--primary }

---

## :symbols-info:&ensp;Overview

Self-hosted cloud storage and collaboration platform.

![release badge](https://img.shields.io/github/v/release/nextcloud/server?label=Release&color=%230091EB){ style='vertical-align: middle;' }

**Port(s)**

- `10081`
{ .no-bullets }

**URL / Access**

- ~~<http://storage-server.internal:10081>~~
{ .no-bullets }
- ~~<http://storage-server-2.internal:10081>~~
{ .no-bullets }

**Credentials**

-   [:services-bitwarden:&ensp;Bitwarden](https://vault.bitwarden.com "Bitwarden Web Vault"){ external-link }
{ .no-bullets }
    - Local Network&ensp;:symbols-move-right:&ensp;"Nextcloud (admin)"
    - Local Network&ensp;:symbols-move-right:&ensp;"Nextcloud (bhaube)"

## :symbols-package-search:&ensp;Deployment Details

| Host Device                                                              | Method                                    | Container Name | Image            | Port(s) |
| :----------------------------------------------------------------------- | :---------------------------------------- | :------------- | :--------------- | :------ |
| [:symbols-server-nas:&nbsp;~~ZimaOS NAS~~](../02_hardware/zimaos_nas.md) | :symbols-container:&nbsp;Docker Container | `nextcloud`    | `nextcloud:32.0` | `10081` |

---

## :symbols-settings:&ensp;Configuration

``` yaml { .mono-title title="compose.yml" linenums="1" }
--8<-- "nextcloud.yml"
```
