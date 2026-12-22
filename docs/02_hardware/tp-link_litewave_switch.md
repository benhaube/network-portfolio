---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: symbols/ethernet-port
title: TP-Link LiteWave Switch
subtitle: Model LS1005G
status: new
description: A gigabit desktop switch (5-port) distributing Ethernet connections to devices in the TV stand in the living room.
tags:
  - Hardware
  - Infrastructure
  - Living Room
  - Network
  - Switch
  - TV Stand
hide:
  - toc
---

![Lucide 'ethernet-port' icon](../assets/icons/tp-link-switch.svg){ width=200 }

# TP-Link LiteWave Switch

_Model LS1005G_

[Manual&ensp;:symbols-notebook-text:](../assets/manuals/LiteWave-Switch-Install-Guide.pdf){ .md-button .md-button--primary }&emsp;[Datasheet&ensp;:symbols-file-chart-column:](../assets/manuals/LiteWave-Switch-Datasheet.pdf){ .md-button .md-button--primary }

---

![TP-Link LS1005G gigabit Ethernet switch](../assets/images/tp-link-ls1005g.png){ width=400 align=right .no-shadow }

## :symbols-info:&ensp;Physical Overview

A gigabit desktop switch _(5-port)_ distributing Ethernet connections to devices in the TV stand in the living room. Located on the back of the TV stand, attached with Velcro.

![model number badge](https://img.shields.io/badge/Model_No.-LS1005G-4ACBD6?logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDI0IDI0IiBmaWxsPSJub25lIiBzdHJva2U9IiM0QUNCRDYiIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIiBjbGFzcz0ibHVjaWRlIGx1Y2lkZS1oYXNoIHByZXZpZXctaWNvbiI+PGxpbmUgeDE9IjQiIHgyPSIyMCIgeTE9IjkiIHkyPSI5Ii8+PGxpbmUgeDE9IjQiIHgyPSIyMCIgeTE9IjE1IiB5Mj0iMTUiLz48bGluZSB4MT0iMTAiIHgyPSI4IiB5MT0iMyIgeTI9IjIxIi8+PGxpbmUgeDE9IjE2IiB4Mj0iMTQiIHkxPSIzIiB5Mj0iMjEiLz48L3N2Zz4K){ style='vertical-align: middle;' }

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
    - Not Supported
-   Management Features:
{ .no-bullets }
    - None &mdash; Unmanaged
-   Hardware Revision:
{ .no-bullets }
    - v5.46

### :symbols-map-pin:&ensp;Location

- <!-- material/tags { include: [Living Room, TV Stand] } -->
{ .no-bullets }

## :symbols-ethernet-port:&ensp;Port Map

| Port # { data-sort-method="number" } | Connected Device                                                                                                            | Status { data-sort-method="none" }                                                                               | Color / Type { data-sort-method="none" } | Notes { data-sort-method="none" } |
| :----------------------------------: | :-------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------- | :--------------------------------------- | :-------------------------------- |
|                  1                   | [:symbols-router:&nbsp;ASUS RT-BE92U](asus_rt-be92u.md#physical-ethernet-ports){ data-preview }                             | ![status badge](https://uptime.rac3r4life.online/api/badge/126/status?label=){ style='vertical-align: middle;' } | White / Cat6                             | Uplink                            |
|                  2                   | [:symbols-cast:&nbsp;Google TV Streamer](../01_infrastructure/mac_address_tables.md#trusted-network){ data-preview }        | ![status badge](https://uptime.rac3r4life.online/api/badge/1/status?label=){ style='vertical-align: middle;' }   | Black / Cat6A                            | `DHCP` `B8:7B:D4:9D:80:F7`        |
|                  3                   | [:symbols-tv-minimal:&nbsp;TCL Smart TV](../01_infrastructure/mac_address_tables.md#trusted-network){ data-preview }        | ![status badge](https://uptime.rac3r4life.online/api/badge/1/status?label=){ style='vertical-align: middle;' }   | Black / Cat5e                            | `DHCP` `4C:53:FD:6A:81:D5`        |
|                  4                   | [:symbols-gamepad-2:&nbsp;Nintendo Switch Dock](../01_infrastructure/mac_address_tables.md#trusted-network){ data-preview } | ![status badge](https://uptime.rac3r4life.online/api/badge/1/status?label=){ style='vertical-align: middle;' }   | Black / Cat5e                            | `DHCP` `74:84:69:34:69:78`        |
|                  5                   | :symbols-ethernet-port:&nbsp;_Empty_                                                                                        | ![status badge](https://uptime.rac3r4life.online/api/badge/1/status?label=){ style='vertical-align: middle;' }   | -                                        | -                                 |
|                  6                   | :symbols-ethernet-port:&nbsp;_Empty_                                                                                        | ![status badge](https://uptime.rac3r4life.online/api/badge/1/status?label=){ style='vertical-align: middle;' }   | -                                        | -                                 |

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
