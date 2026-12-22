---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: symbols/cloud
title: Title
subtitle: Subtitle
description: Description
status: new
tags:
  - Active
  - Container
  - Service
  - Software
hide:
  - toc
---

<!-- 
All page title icons on the site have been 
standardized for a uniform aesthetic with
icons that have many different shapes/sizes.

All service icons are 26x26 with a background 
rectangle that has a 4.5x4.5 border radius.
The service icon is sized so there is 2px
padding in the largest dimension.

Lucide icons are 28x28 with a background
rectangle that has a 4.85x4.85 border radius
to match the 26x26 icons. The Lucide icons
are larger to maintain the same 2px padding
while keeping `stroke-width="2"`.
-->

![Page Title Icon](../assets/icons/icon.svg){ width=200 }

# Title

_Subtitle_

[GitHub&ensp;:brands-github:](https://github.com){ .md-button .md-button--primary }&emsp;[Documentation&ensp;:symbols-files:](https://docs.github.com/en){ .md-button .md-button--primary }

---

<!-- 
All service screenshots are 1610x1120,
then resized to 60% of their original
size (966x672) to optimize storage and bandwidth. 
--->

![Service screenshot](../assets/screenshots/screenshot.png){ width=400 align=right .on-glb }

## :symbols-info:&ensp;Overview

Insert description of service here

![status badge](https://uptime.rac3r4life.online/api/badge/1/status){ style='vertical-align: middle;' }&ensp;![uptime badge](https://uptime.rac3r4life.online/api/badge/1/uptime){ style='vertical-align: middle;' }&ensp;![cert expire badge](https://uptime.rac3r4life.online/api/badge/1/cert-exp){ style='vertical-align: middle;' }&ensp;![release badge](https://img.shields.io/github/v/tag/{user}/{repo}?label=Release&color=%23{color}){ style='vertical-align: middle;' }

**Port(s)**

- `1234`
{ .no-bullets }

**URL / Access**

- <https://example.com>
{ .no-bullets }

**Credentials**

-   [:services-bitwarden:&ensp;Bitwarden](https://vault.bitwarden.com "Bitwarden Web Vault"){ external-link }
{ .no-bullets }
    - Folder&ensp;:symbols-move-right:&ensp;"Credential Entry"

## :symbols-package-search:&ensp;Deployment Details

| Host Device                                      | Method                                    | Container Name   | Image            | Status { data-sort-method="none" }                                                                             | Port(s) |
| :----------------------------------------------- | :---------------------------------------- | :--------------- | :--------------- | :------------------------------------------------------------------------------------------------------------- | :------ |
| [:devices-icon:&nbsp;Device](device_template.md) | :symbols-container:&nbsp;Docker Container | `container-name` | `image_name:tag` | ![status badge](https://uptime.rac3r4life.online/api/badge/1/status?label=){ style='vertical-align: middle;' } | `1234`  |
| [:devices-icon:&nbsp;Device](device_template.md) | :symbols-tux:&nbsp;Native Linux           | `N/A`            | `N/A`            | ![status badge](https://uptime.rac3r4life.online/api/badge/1/status?label=){ style='vertical-align: middle;' } | `1234`  |

---

## :symbols-settings:&ensp;Configuration

``` bash title="" linenums="1"
# Paste your docker-compose.yaml or docker run command here!
docker run -d \
  --name=homeassistant \
  --restart=unless-stopped \
  -v /path/to/config:/config \
  --network=host \
  homeassistant/home-assistant:stable
```
