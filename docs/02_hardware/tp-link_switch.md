---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: symbols/ethernet-port
title: TP-Link Switch
subtitle: Model SG105
description: A gigabit desktop switch (5-port) distributing Ethernet connections to devices in the office.
tags:
  - Hardware
  - Infrastructure
  - Network
  - Office 
  - Printer Cart
  - Switch
hide:
  - toc
---

![Lucide 'ethernet-port' icon](../assets/icons/tp-link-switch.svg){ width=200 }

# TP-Link Switch

_Model SG105_

[Manual&ensp;:symbols-notebook-text:](../assets/manuals/TL-SG105.pdf){ .md-button .md-button--primary }&emsp;[Datasheet&ensp;:symbols-file-chart-column:](../assets/manuals/TL-SG105_info.pdf){ .md-button .md-button--primary }

---

![TP-Link SG105 gigabit Ethernet switch](../assets/images/tp-link-sg105.png){ width=400 align=right .no-shadow }

## :symbols-info:&ensp;Physical Overview

A gigabit desktop switch _(5-port)_ distributing Ethernet connections to devices in the office. It is located on the floor underneath the stationary printer cart.

![model number badge](https://img.shields.io/badge/Model_No.-SG105-4ACBD6?logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDI0IDI0IiBmaWxsPSJub25lIiBzdHJva2U9IiM0QUNCRDYiIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIiBjbGFzcz0ibHVjaWRlIGx1Y2lkZS1oYXNoIHByZXZpZXctaWNvbiI+PGxpbmUgeDE9IjQiIHgyPSIyMCIgeTE9IjkiIHkyPSI5Ii8+PGxpbmUgeDE9IjQiIHgyPSIyMCIgeTE9IjE1IiB5Mj0iMTUiLz48bGluZSB4MT0iMTAiIHgyPSI4IiB5MT0iMyIgeTI9IjIxIi8+PGxpbmUgeDE9IjE2IiB4Mj0iMTQiIHkxPSIzIiB5Mj0iMjEiLz48L3N2Zz4K){ style='vertical-align: middle;' }

**Power Source**

- :symbols-plug:&ensp;Wall Wart _(5V / 0.6A)_
{ .no-bullets }

**Specs**

-   Throughput:
{ .no-bullets }
    - Five 1 GbE ports
    - 10 Gb/s total switching capacity
-   Jumbo Frames:
{ .no-bullets }
    - Supported _(16 KB)_
-   Management Features:
{ .no-bullets }
    - Loopback Detection

### :symbols-map-pin:&ensp;Location

- <!-- material/tags { include: [Office, Printer Cart] } -->
{ .no-bullets }

## :symbols-ethernet-port:&ensp;Port Map

| Port # { data-sort-method="number" } | Connected Device                                                                              | Status { data-sort-method="none" }                                                                               | Color / Type { data-sort-method="none" } | Notes { data-sort-method="none" }   |
| :----------------------------------: | :-------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------- | :--------------------------------------- | :---------------------------------- |
|                  1                   | [:symbols-pc-case:&nbsp;Ben's Desktop](bens_desktop.md#network-configuration){ data-preview } | ![status badge](https://uptime.rac3r4life.online/api/badge/160/status?label=){ style='vertical-align: middle;' } | White / Cat5e                            | `192.168.50.10` `3C:7C:3F:0D:A9:CD` |
|                  2                   | [:symbols-pc-case:&nbsp;Rob's Desktop](robs_desktop.md#network-configuration){ data-preview } | ![status badge](https://uptime.rac3r4life.online/api/badge/205/status?label=){ style='vertical-align: middle;' } | White / Cat5e                            | `192.168.50.12` `50:EB:F6:59:74:C3` |
|                  3                   | [:symbols-server:&nbsp;Pi 4B Server](pi_4b_server.md#network-configuration){ data-preview }   | ![status badge](https://uptime.rac3r4life.online/api/badge/120/status?label=){ style='vertical-align: middle;' } | White / Cat5e                            | `192.168.50.2` `E4:5F:01:A4:60:07`  |
|                  4                   | :symbols-ethernet-port:&nbsp;_Empty_                                                          | ![status badge](https://uptime.rac3r4life.online/api/badge/1/status?label=){ style='vertical-align: middle;' }   | -                                        | -                                   |
|                  5                   | [:symbols-router:&nbsp;ASUS RT-AX55](asus_rt-ax55.md#physical-ethernet-ports){ data-preview } | ![status badge](https://uptime.rac3r4life.online/api/badge/127/status?label=){ style='vertical-align: middle;' } | Black / Cat6A                            | Uplink                              |

---

## :symbols-sticky-notes:&ensp;Maintenance & Notes

!!! visual inline "Visual Indicators"

    :symbols-led:&ensp;**Green LED**

    - 10/100/1000 Mb/s
    { .no-bullets }

    :symbols-led-on:&ensp;**Flashing**

    - Network Activity
    { .no-bullets }

!!! warning inline "Troubleshooting"

    Hard reboot required if traffic stalls _(unplug power for 60s)_.
