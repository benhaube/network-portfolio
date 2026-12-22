---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: symbols/globe
title: Hitron Modem
subtitle: DOCSIS 3.1 Cable Modem
description: The DOCSIS 3.1 cable modem that communicates with the ISP (Xfinity). Located in the 10-inch server rack.
tags:
  - Hardware
  - Infrastructure
  - ISP
  - Living Room
  - Network
  - Server Rack
hide:
  - toc
---

![Lucide 'globe' icon](../assets/icons/globe.svg){ width=200 }

# Hitron Modem

_DOCSIS 3.1 Cable Modem_

[Xfinity Account&ensp;:brands-xfinity:](https://login.xfinity.com/login){ .md-button .md-button--primary }&emsp;[OpenSpeedTest&ensp;:services-openspeedtest:](https://openspeedtest.com){.md-button .md-button--primary}&emsp;[User Manual&ensp;:symbols-notebook-text:](../assets/manuals/CODA_User_Manual.pdf){ .md-button .md-button--primary }

---

![Hitron CODA56 DOCSIS 3.1 cable modem](../assets/images/hitron-coda.png){ width=400 align=right .no-shadow }

## :symbols-info:&ensp;Device Overview

The DOCSIS 3.1 cable modem that communicates with the ISP _([Xfinity](https://www.xfinity.com/overview){ external-link })_. Located in the 10-inch server rack.

![status badge](https://uptime.rac3r4life.online/api/badge/158/status){ style='vertical-align: middle;' }&ensp;![uptime badge](https://uptime.rac3r4life.online/api/badge/158/uptime){ style='vertical-align: middle;' }&ensp;![firmware version badge](https://img.shields.io/badge/Firmware-v7.3.5.3.2b2-009CE5?logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDI0IDI0IiBmaWxsPSJub25lIiBzdHJva2U9IiMwMDlDRTUiIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIiBjbGFzcz0ibHVjaWRlIGx1Y2lkZS1jcHUgcHJldmlldy1pY29uIj48cGF0aCBkPSJNMTIgMjB2MiIvPjxwYXRoIGQ9Ik0xMiAydjIiLz48cGF0aCBkPSJNMTcgMjB2MiIvPjxwYXRoIGQ9Ik0xNyAydjIiLz48cGF0aCBkPSJNMiAxMmgyIi8+PHBhdGggZD0iTTIgMTdoMiIvPjxwYXRoIGQ9Ik0yIDdoMiIvPjxwYXRoIGQ9Ik0yMCAxMmgyIi8+PHBhdGggZD0iTTIwIDE3aDIiLz48cGF0aCBkPSJNMjAgN2gyIi8+PHBhdGggZD0iTTcgMjB2MiIvPjxwYXRoIGQ9Ik03IDJ2MiIvPjxyZWN0IHg9IjQiIHk9IjQiIHdpZHRoPSIxNiIgaGVpZ2h0PSIxNiIgcng9IjIiLz48cmVjdCB4PSI4IiB5PSI4IiB3aWR0aD0iOCIgaGVpZ2h0PSI4IiByeD0iMSIvPjwvc3ZnPgo=){ style='vertical-align: middle;' }

### :symbols-map-pin:&ensp;Location

- <!-- material/tags { include: [Living Room, Server Rack] } -->
{ .no-bullets }

## :symbols-network:&ensp;Network Configuration

| Interface { data-sort-method="number" } | Status { data-sort-method="none" }                                                                               | IP Address { data-sort-method="dotsep" } | MAC Address         | Connected To                                                                           |
| :-------------------------------------- | :--------------------------------------------------------------------------------------------------------------- | :--------------------------------------- | :------------------ | :------------------------------------------------------------------------------------- |
| LAN 1                                   | ![status badge](https://uptime.rac3r4life.online/api/badge/158/status?label=){ style='vertical-align: middle;' } | `192.168.100.1`                          | `00:1c:73:00:00:99` | [:symbols-router:&nbsp;ASUS RT-BE92U](asus_rt-be92u.md#wan-connection){ data-preview } |
| LAN 2                                   | ![status badge](https://uptime.rac3r4life.online/api/badge/1/status?label=){ style='vertical-align: middle;' }   | `Unused`                                 | `-`                 | -                                                                                      |

---

## :symbols-sticky-notes:&ensp;Maintenance & Notes

!!! config "Critical Configurations"

    :symbols-globe-off:&ensp;**WAN Down**

    :   If WAN connection goes down, unplug power from modem for 60-seconds to reboot.

    :symbols-monitor-cog:&ensp;**Access WebUI**

    :   To access the modem's Web UI enter `https://192.168.100.1`.
