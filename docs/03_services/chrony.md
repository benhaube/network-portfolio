---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: symbols/refresh-cw-clock
title: Chrony
subtitle: NTP Server
description: A versatile implementation of the Network Time Protocol. It can synchronize the system clock with NTP servers, reference clocks (e.g. GPS receiver), and manual input using wristwatch and keyboard.
tags:
  - Active
  - Infrastructure
  - Native
  - Service
hide:
  - toc
---

![Chrony Icon](../assets/icons/clock-refresh-cw-color.svg){ width=200 }

# Chrony

_NTP Server_

[Gitlab&ensp;:brands-gitlab:](https://gitlab.com/chrony/chrony){ .md-button .md-button--primary }&emsp;[Documentation&ensp;:symbols-files:](https://chrony-project.org/documentation.html){ .md-button .md-button--primary }

---

![Chrony / ntpMerlin settings on ASUS Router](../assets/screenshots/chrony-ntpMerlin.png){ width=400 align=right .on-glb }

## :symbols-info:&ensp;Overview

A versatile implementation of the Network Time Protocol. It can synchronize the system clock with NTP servers, reference clocks _(e.g. GPS receiver)_, and manual input using wristwatch and keyboard.

![status badge](https://uptime.rac3r4life.online/api/badge/113/status){ style='vertical-align: middle;' }&ensp;![uptime badge](https://uptime.rac3r4life.online/api/badge/113/uptime){ style='vertical-align: middle;' }&ensp;![release badge](https://img.shields.io/github/v/tag/mlichvar/chrony?label=Release){ style='vertical-align: middle;' }

**Port(s)**

- `123`
{ .no-bullets }

**URL / Access**

- `192.168.50.1:123`
{ .no-bullets }
- `asusrouter.internal:123`
{ .no-bullets }

**Credentials**

-   [:services-bitwarden:&ensp;Bitwarden](https://vault.bitwarden.com "Bitwarden Web Vault"){ external-link }
{ .no-bullets }
    - Local Network&ensp;:symbols-move-right:&ensp;"ASUS Router"
    - SSH Key&ensp;:symbols-move-right:&ensp;"admin@asusrouter"

## :symbols-package-search:&ensp;Deployment Details

| Host Device                                                            | Method                          | Container Name | Image | Status { data-sort-method="none" }                                                                               | Port(s) |
| :--------------------------------------------------------------------- | :------------------------------ | :------------- | :---- | :--------------------------------------------------------------------------------------------------------------- | :------ |
| [:symbols-router:&nbsp;ASUS RT-BE92U](../02_hardware/asus_rt-be92u.md) | :symbols-tux:&nbsp;Native Linux | `-`            | `-`   | ![status badge](https://uptime.rac3r4life.online/api/badge/113/status?label=){ style='vertical-align: middle;' } | `123`   |

## :symbols-settings:&ensp;Configuration

!!! info

    The **"NTP Director"** feature on the **ASUS RT-BE92U** wireless router is enabled. This ensures network clients without the ability to change their network time settings are forced to use the Chrony server. This works by intercepting and redirecting all outbound packets on port `123`, so all servers and clients on the network have a single source of truth for time synchronization.

### :symbols-server:&ensp;Server

``` nt { .mono-title title="/opt/share/ntpmerlin.d/chrony.conf" linenums="1" }
--8<-- "chrony.conf"
```

### :symbols-monitor-smartphone:&ensp;Clients

``` nt { .mono-title title="/etc/chrony.conf" linenums="1" }
--8<-- "chrony-client.conf"
```
