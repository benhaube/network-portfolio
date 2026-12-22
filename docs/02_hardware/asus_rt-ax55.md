---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: symbols/router
title: ASUS RT-AX55
subtitle: AiMesh Node
description: A secondary router located on the stationary printer cart in the office upstairs, acting as an "AiMesh" node to expand Wi-Fi coverage to the upper levels.
tags:
  - Hardware
  - Infrastructure
  - Network
  - Office 
  - Printer Cart
  - Router
hide:
  - toc
---

![Lucide 'router' icon](../assets/icons/asus-router.svg){ width=200 }

# ASUS RT-AX55

_AiMesh Node_

[Asuswrt-Merlin Wiki&ensp;:symbols-book-open-text:](hhttps://github.com/Asuswrt-Merlin/asuswrt-merlin.ng/wiki){ .md-button .md-button--primary }&emsp;[Router Settings&ensp;:symbols-sliders-horizontal:](https://asusrouter.internal:8443/Main_Login.asp){ .md-button .md-button--primary }&emsp;[User Manual&ensp;:symbols-notebook-text:](../assets/manuals/RT-AX55_Manual.pdf){ .md-button .md-button--primary }

---

![ASUS RT-AX55 802.11ax wireless router](../assets/images/asus-rt-ax55.png){ width=400 align=right .no-shadow }

## :symbols-info:&ensp;Device Overview

A secondary router located on the stationary printer cart in the office upstairs, acting as an "_AiMesh_" node to expand Wi-Fi coverage to the upper levels. All settings and firmware updates are managed through the main router's Web-UI.

![status badge](https://uptime.rac3r4life.online/api/badge/127/status){ style='vertical-align: middle;' }&ensp;![uptime badge](https://uptime.rac3r4life.online/api/badge/127/uptime){ style='vertical-align: middle;' }&ensp;![firmware version badge](https://img.shields.io/github/v/tag/Asuswrt-Merlin/asuswrt-merlin.ng?sort=semver&filter=3004.*&label=Firmware&color=1982FF&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDI0IDI0IiBmaWxsPSJub25lIiBzdHJva2U9IiMxOTgyRkYiIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIiBjbGFzcz0ibHVjaWRlIGx1Y2lkZS1jcHUgcHJldmlldy1pY29uIj48cGF0aCBkPSJNMTIgMjB2MiIvPjxwYXRoIGQ9Ik0xMiAydjIiLz48cGF0aCBkPSJNMTcgMjB2MiIvPjxwYXRoIGQ9Ik0xNyAydjIiLz48cGF0aCBkPSJNMiAxMmgyIi8+PHBhdGggZD0iTTIgMTdoMiIvPjxwYXRoIGQ9Ik0yIDdoMiIvPjxwYXRoIGQ9Ik0yMCAxMmgyIi8+PHBhdGggZD0iTTIwIDE3aDIiLz48cGF0aCBkPSJNMjAgN2gyIi8+PHBhdGggZD0iTTcgMjB2MiIvPjxwYXRoIGQ9Ik03IDJ2MiIvPjxyZWN0IHg9IjQiIHk9IjQiIHdpZHRoPSIxNiIgaGVpZ2h0PSIxNiIgcng9IjIiLz48cmVjdCB4PSI4IiB5PSI4IiB3aWR0aD0iOCIgaGVpZ2h0PSI4IiByeD0iMSIvPjwvc3ZnPgo=){ style='vertical-align: middle;' }

**Hostname**

- `RT-AX55-1360`
{ .no-bullets }

**FQDN**

- `aimesh-node.internal`
{ .no-bullets }

**OS / Firmware**

- [:symbols-wizard-hat:&ensp;asuswrt](https://www.asus.com/us/content/asuswrt/){ external-link }
{ .no-bullets }

**Credentials**

-   [:services-bitwarden:&ensp;Bitwarden](https://vault.bitwarden.com "Bitwarden Web Vault"){ external-link }
{ .no-bullets }
    - Local Network&ensp;:symbols-move-right:&ensp;"Asus Router"
    - SSH keys&ensp;:symbols-move-right:&ensp;"AiMesh Node"

### :symbols-map-pin:&ensp;Location

- <!-- material/tags { include: [Office, Printer Cart] } -->
{ .no-bullets }

## :symbols-network:&ensp;Network Configuration

### :symbols-globe:&ensp;WAN Connection

| Interface { data-sort-method="number" } | Status { data-sort-method="none" }                                                                              | IP Address { data-sort-method="dotsep" } | MAC Address         | Connected To { data-sort-method="none" } |
| :-------------------------------------- | :-------------------------------------------------------------------------------------------------------------- | :--------------------------------------- | :------------------ | :--------------------------------------- |
| `wan0`                                  | ![wan0 status](https://uptime.rac3r4life.online/api/badge/127/status?label=){ style='vertical-align: middle;' } | `192.168.50.243`                         | `7C:10:C9:DF:13:60` | Network backhaul                         |

### :lucide-graph-star:&ensp;Virtual Local Networks

| VLAN { data-sort-method="number" } | Status { data-sort-method="none" }                                                                                | DNS Server(s) { data-sort-method="dotsep" } | CIDR { data-sort-method="dotsep" } | Gateway { data-sort-method="dotsep" } | Broadcast { data-sort-method="dotsep" } | DHCP Range { data-sort-method="none" } |
| :--------------------------------- | :---------------------------------------------------------------------------------------------------------------- | :------------------------------------------ | :--------------------------------- | :------------------------------------ | :-------------------------------------- | :------------------------------------- |
| :symbols-shield:&nbsp;VLAN50       | ![VLAN50 status](https://uptime.rac3r4life.online/api/badge/126/status?label=){ style='vertical-align: middle;' } | `192.168.50.6` `192.168.50.2`               | `192.168.50.0/24`                  | `192.168.50.1`                        | `192.168.50.255`                        | `.22` to `.254`                        |
| :symbols-shield-house:&nbsp;VLAN53 | ![VLAN53 status](https://uptime.rac3r4life.online/api/badge/168/status?label=){ style='vertical-align: middle;' } | `9.9.9.9` `149.112.112.112`                 | `192.168.53.0/24`                  | `192.168.53.1`                        | `192.168.53.255`                        | `.3` to `.254`                         |

### :symbols-wifi-lock:&ensp;Wi-Fi Networks

| SSID     | VLAN { data-sort-method="number" } |                        WAN Access                        | CIDR { data-sort-method="dotsep" } | Frequency { data-sort-method="number" } | Notes                                |
| :------- | :--------------------------------- | :------------------------------------------------------: | :--------------------------------- | :-------------------------------------- | :----------------------------------- |
| _Home_   | VLAN50                             | <span aria-label="Yes" role="img">:symbols-check:</span> | `192.168.50.0/24`                  | 2.4 GHz, 5 GHz                          | :symbols-shield:&nbsp;Trusted VLAN   |
| *2G_IoT* | VLAN53                             |   <span aria-label="No" role="img">:symbols-x:</span>    | `192.168.53.0/24`                  | 2.4 GHz                                 | :symbols-shield-house:&nbsp;IoT VLAN |

### :symbols-ethernet-port:&ensp;Physical Ethernet Ports

| Port { data-sort-method="number" } | Connected Device                                                                          | Color / Type { data-sort-method="none" } | Notes { data-sort-method="none" } |
| :--------------------------------: | :---------------------------------------------------------------------------------------- | :--------------------------------------- | :-------------------------------- |
|               WAN 0                | :symbols-network:&nbsp;Local Network                                                      | White / Cat5e                            | Network backhaul                  |
|               LAN 1                | [:symbols-ethernet-port:&nbsp;TP-Link Switch](tp-link_switch.md#port-map){ data-preview } | Black / Cat6A                            | 1 Gb/s Uplink                     |
|               LAN 2                | :symbols-ethernet-port:&nbsp;_Empty_                                                      | -                                        | -                                 |
|               LAN 3                | :symbols-ethernet-port:&nbsp;_Empty_                                                      | -                                        | -                                 |
|               LAN 4                | :symbols-ethernet-port:&nbsp;_Empty_                                                      | -                                        | -                                 |

## :symbols-cloud:&ensp;Services & Containers

### :symbols-tux:&ensp;Native

| Service                                                     | Port(s) { data-sort-method="number" } | Status { data-sort-method="none" }                                                                             | Role / Notes { data-sort-method="none" }                                           |
| :---------------------------------------------------------- | :-----------------------------------: | :------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------- |
| [:symbols-square-terminal:&nbsp;SSH](../03_services/ssh.md) |                 `22`                  | ![SSH status](https://uptime.rac3r4life.online/api/badge/214/status?label=){ style='vertical-align: middle;' } | Secure encrypted communication between two trusted hosts over an insecure network. |

---

## :symbols-sticky-notes:&ensp;Maintenance & Notes

!!! config inline end "Critical Configurations"

    **:lucide-graph-star:&ensp;AiMesh Node**

    :   The AiMesh Node acts like a "dumb" wireless access point. All available settings for the AiMesh node are available through the main router's Web-UI. See [ASUS RT-BE92U](asus_rt-be92u.md#device-overview){ data-preview }.

### :symbols-rotate-cw-clock:&ensp;Update Process

Automatic firmware updates are enabled. The firmware version and status is available through the main router's Web-UI.  

### :symbols-cloud-upload:&ensp;Backup Policy

No backup is needed for AiMesh node.
