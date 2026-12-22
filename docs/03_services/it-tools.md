---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: services/it-tools
title: IT-Tools
subtitle: Handy Tools for Devs
description: Handy tools for network administrators and developers.
tags:
  - Active
  - Container
  - Development
  - Service
  - Tools
hide:
  - toc
---

![IT-Tools Icon](../assets/icons/it-tools.svg){ width=200 }

# IT-Tools

_Handy Tools for Devs_

[GitHub&ensp;:brands-github:](https://github.com/sharevb/it-tools/){ .md-button .md-button--primary }&emsp;[Documentation&ensp;:symbols-files:](https://deepwiki.com/sharevb/it-tools){ .md-button .md-button--primary }

---

![IT-Tools homepage](../assets/screenshots/it-tools-home-light.png#only-light){ width=400 align=right .on-glb }
![IT-Tools homepage](../assets/screenshots/it-tools-home-dark.png#only-dark){ width=400 align=right .on-glb }

## :symbols-info:&ensp;Overview

Handy tools for network administrators and developers.

![status badge](https://uptime.rac3r4life.online/api/badge/164/status){ style='vertical-align: middle;' }&ensp;![uptime badge](https://uptime.rac3r4life.online/api/badge/164/uptime){ style='vertical-align: middle;' }&ensp;![cert expire badge](https://uptime.rac3r4life.online/api/badge/138/cert-exp){ style='vertical-align: middle;' }&ensp;![release badge](https://img.shields.io/github/v/release/sharevb/it-tools?label=Release&color=%2318a058){ style='vertical-align: middle;' }

**Port(s)**

- `8080`
{ .no-bullets }
- `8000`
{ .no-bullets }

**URL / Access**

- <http://pi-server.internal:8080/>
{ .no-bullets }
- <https://it-tools.rac3r4life.online>
{ .no-bullets }

## :symbols-package-search:&ensp;Deployment Details

| Host Device                                                          | Method                                    | Container Name                 | Image                                         | Status { data-sort-method="none" }                                                                               | Port(s) |
| :------------------------------------------------------------------- | :---------------------------------------- | :----------------------------- | :-------------------------------------------- | :--------------------------------------------------------------------------------------------------------------- | :------ |
| [:symbols-server:&nbsp;Pi 4B Server](../02_hardware/pi_4b_server.md) | :symbols-container:&nbsp;Docker Container | `it-tools`                     | `sharevb/it-tools:latest`                     | ![status badge](https://uptime.rac3r4life.online/api/badge/9/status?label=){ style='vertical-align: middle;' }   | `8080`  |
| -                                                                    | :symbols-container:&nbsp;Docker Container | `network-utils-ws`             | `sharevb/network-utils-ws:latest`             | ![status badge](https://uptime.rac3r4life.online/api/badge/165/status?label=){ style='vertical-align: middle;' } | `8000`  |
| -                                                                    | :symbols-container:&nbsp;Docker Container | `docker-image-download-server` | `sharevb/docker-image-download-server:latest` | ![status badge](https://uptime.rac3r4life.online/api/badge/187/status?label=){ style='vertical-align: middle;' } | `3000`  |

---

## :symbols-settings:&ensp;Configuration

--8<-- "managed-by-arcane.md"

``` yaml { .mono-title title="/opt/stacks/it-tools/compose.yaml" linenums="1" }
--8<-- "it-tools.yml"
```
