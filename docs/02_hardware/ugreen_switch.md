---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: symbols/ethernet-port
title: Ugreen Switch
subtitle: Model UM106X
description: A rack-mounted 2.5 gigabit switch in the living room with a 10 Gb/s SFP+ uplink to the router, distributing Ethernet connections to the devices in the 10-inch server rack with extra ports available for future network expansion.
tags:
  - Hardware
  - Infrastructure
  - Living Room
  - Network
  - Server Rack
  - Switch
hide:
  - toc
---

![Lucide 'ethernet-port' icon](../assets/icons/ugreen-switch.svg){ width=200 }

# Ugreen Switch

_Model UM106X_

[Manual&ensp;:symbols-notebook-text:](../assets/manuals/Ugreen_CM106X_Manual.pdf){ .md-button .md-button--primary }&emsp;[Datasheet&ensp;:symbols-file-chart-column:](../assets/manuals/Ugreen_CM106X_Datasheet.pdf){ .md-button .md-button--primary }

---

![Ugreen UM106X multi-gigabit Ethernet switch with 10Gb SFP+](../assets/images/ugreen-um106x.png){ width=400 align=right .no-shadow }

## :symbols-info:&ensp;Physical Overview

A rack-mounted 2.5 gigabit switch in the living room with a 10 Gb/s SFP+ uplink to the router, distributing Ethernet connections to the devices in the 10-inch server rack with extra ports available for future network expansion.

![model number badge](https://img.shields.io/badge/Model_No.-UM106X-02D591?logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDI0IDI0IiBmaWxsPSJub25lIiBzdHJva2U9IiMwMkQ1OTEiIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIiBjbGFzcz0ibHVjaWRlIGx1Y2lkZS1oYXNoIHByZXZpZXctaWNvbiI+PGxpbmUgeDE9IjQiIHgyPSIyMCIgeTE9IjkiIHkyPSI5Ii8+PGxpbmUgeDE9IjQiIHgyPSIyMCIgeTE9IjE1IiB5Mj0iMTUiLz48bGluZSB4MT0iMTAiIHgyPSI4IiB5MT0iMyIgeTI9IjIxIi8+PGxpbmUgeDE9IjE2IiB4Mj0iMTQiIHkxPSIzIiB5Mj0iMjEiLz48L3N2Zz4K){ style='vertical-align: middle;' }

**Power Source**

- :symbols-plug:&ensp;Wall wart _(12.0V / 1.0A)_
{ .no-bullets }

**Specs**

-   Throughput:
{ .no-bullets }
    - Five 2.5 Gb/s Ports
    - One SFP+ 10 Gb/s Uplink *(from [ASUS RT-BE92U](asus_rt-be92u.md#physical-ethernet-ports){ data-preview } router)*
    - 45 Gb/s Total Switching Capacity
-   Jumbo Frames:
{ .no-bullets }
    - Supported _(12 KB)_
-   Management Features:
{ .no-bullets }
    - VLAN
    - Link Aggregation
    - Loopback Detection
    - 802.11ab LLDP

### :symbols-map-pin:&ensp;Location

- <!-- material/tags { include: [Living Room, Server Rack] } -->
{ .no-bullets } 

## :symbols-ethernet-port:&ensp;Port Map

| Port # { data-sort-method="number" } | Connected Device                                                                                   | Status { data-sort-method="none" }                                                                               | Color / Type { data-sort-method="none" } | Notes { data-sort-method="none" }                          |
| :----------------------------------: | :------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------- | :--------------------------------------- | :--------------------------------------------------------- |
|                  1                   | [:symbols-laptop-minimal:&nbsp;Rob's Laptop](robs_laptop.md#network-configuration){ data-preview } | ![status badge](https://uptime.rac3r4life.online/api/badge/208/status?label=){ style='vertical-align: middle;' } | White / Cat5e                            | 2.5 Gb/s &mdash; `192.168.50.16` `E8:9C:25:90:8B:11`       |
|                  2                   | :symbols-ethernet-port:&nbsp;_Empty_                                                               | ![status badge](https://uptime.rac3r4life.online/api/badge/1/status?label=){ style='vertical-align: middle;' }   | -                                        | 2.5 Gb/s                                                   |
|                  3                   | :symbols-ethernet-port:&nbsp;_Empty_                                                               | ![status badge](https://uptime.rac3r4life.online/api/badge/1/status?label=){ style='vertical-align: middle;' }   | -                                        | 2.5 Gb/s                                                   |
|                  4                   | [:symbols-server-nas:&nbsp;ZimaOS NAS](zimaos_nas.md#network-configuration){ data-preview }        | ![status badge](https://uptime.rac3r4life.online/api/badge/123/status?label=){ style='vertical-align: middle;' } | Blue / Cat6A                             | 2.5 Gb/s &mdash; `eth1` `192.168.50.5` `00:E0:4C:5B:9A:95` |
|                  5                   | [:symbols-server-nas:&nbsp;ZimaOS NAS](zimaos_nas.md#network-configuration){ data-preview }        | ![status badge](https://uptime.rac3r4life.online/api/badge/122/status?label=){ style='vertical-align: middle;' } | Yellow / Cat6A                           | 2.5 Gb/s &mdash; `eth0` `192.168.50.4` `00:E0:4C:5B:9A:96` |
|                  6                   | [:symbols-router:&nbsp;ASUS RT-BE92U](asus_rt-be92u.md#physical-ethernet-ports){ data-preview }    | ![status badge](https://uptime.rac3r4life.online/api/badge/126/status?label=){ style='vertical-align: middle;' } | Red / Cat6A                              | 10 Gb/s &mdash; SFP+ Ethernet Transceiver                  |

---

## :symbols-sticky-notes:&ensp;Maintenance & Notes

!!! visual inline "Visual Indicators"

    **Ethernet Ports:**

    :symbols-led:&ensp;**Green:** 2500 Mb/s

    :symbols-led:&ensp;**Amber:** 10/100/1000 Mb/s

    :symbols-led-on:&ensp;**Flashing:** Network Activity

    **SFP+ Ports:**

    :symbols-led:&ensp;**Green:** 10 Gb/s

    :symbols-led:&ensp;**Amber:** 1000 / 2500 Mb/s

    :symbols-led-on:&ensp;**Flashing:** Network Activity

!!! warning inline "Troubleshooting"

    Hard reboot required if traffic stalls _(unplug power for 60s)_.
