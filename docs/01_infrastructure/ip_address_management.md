---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: symbols/binary
title: IP Address Management
subtitle: Organized IP Address Space
description: This page contains information about IPAM, VPNs, and VLANs encompassed by the LAN.
tags:
  - DNS
  - Network
  - Remote Access
  - Router
  - Server
  - VLAN
  - VPN
hide:
  - toc
---

![Lucide `binary` icon](../assets/icons/binary.svg){ width=200 }

# IP Address Management

_Organized IP Address Space_

!!! question "FAQ"

    **What is IPAM?**

    :   **IP Address Management** is a systematic approach to planning, tracking, and managing IP address space and associated services like DNS and DHCP within a network.

---

## :lucide-graph-star:&ensp;Virtual Local Networks

| VLAN { data-sort-method="number" }                               | SSID                                                           | CIDR { data-sort-method="dotsep" } | DNS Servers { data-sort-method="dotsep" } | Status { data-sort-method="none" }                                                                                   |          WAN Access { data-sort-method="none" }          | Role / Notes                           |
| :--------------------------------------------------------------- | :------------------------------------------------------------- | :--------------------------------- | :---------------------------------------- | :------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------: | :------------------------------------- |
| [VLAN50](../02_hardware/asus_rt-be92u.md#virtual-local-networks) | [_Home_](../02_hardware/asus_rt-be92u.md#wi-fi-networks)       | `192.168.50.0/24`                  | `192.168.50.6` `192.168.50.2`             | ![VLAN50 status](https://uptime.rac3r4life.online/api/badge/126/status?label=){ style='vertical-align: middle;' }    | <span aria-label="Yes" role="img">:symbols-check:</span> | :symbols-shield:&nbsp;Trusted VLAN     |
| [VLAN52](../02_hardware/asus_rt-be92u.md#virtual-local-networks) | [_Home_Guest_](../02_hardware/asus_rt-be92u.md#wi-fi-networks) | `192.168.52.0/24`                  | `9.9.9.9` `149.112.112.112`               | ![VLAN52 status](https://uptime.rac3r4life.online/api/badge/167/status?label=){ style='vertical-align: middle;' }    | <span aria-label="Yes" role="img">:symbols-check:</span> | :symbols-shield-user:&nbsp;Guest VLAN  |
| [VLAN53](../02_hardware/asus_rt-be92u.md#virtual-local-networks) | [_2G_IoT_](../02_hardware/asus_rt-be92u.md#wi-fi-networks)     | `192.168.53.0/24`                  | `9.9.9.9` `149.122.122.122`               | ![VLAN53 status](https://uptime.rac3r4life.online/api/badge/168/status?label=){ style='vertical-align: middle;' }    |   <span aria-label="No" role="img">:symbols-x:</span>    | :symbols-shield-house:&nbsp;IoT VLAN   |
| [WG0](../03_services/wireguard_server.md)                        | -                                                              | `10.6.0.0/24`                      | `10.6.0.1`                                | ![WireGuard status](https://uptime.rac3r4life.online/api/badge/114/status?label=){ style='vertical-align: middle;' } | <span aria-label="Yes" role="img">:symbols-check:</span> | :symbols-waypoints:&nbsp;WireGuard VPN |
| [WG1](../03_services/wireguard_server.md)                        | -                                                              | `10.8.0.0/24`                      | `10.8.0.1`                                | ![WireGuard status](https://uptime.rac3r4life.online/api/badge/210/status?label=){ style='vertical-align: middle;' } | <span aria-label="Yes" role="img">:symbols-check:</span> | :symbols-waypoints:&nbsp;WireGuard VPN |

## :symbols-router:&ensp;Core Infrastructure

| Device                                                                                               | VLAN   | IP Address { data-sort-method="dotsep" } | Hostname        | Status { data-sort-method="none" }                                                                                        | Role / Notes { data-sort-method="none" }                                                                                            |
| :--------------------------------------------------------------------------------------------------- | :----- | :--------------------------------------- | :-------------- | :------------------------------------------------------------------------------------------------------------------------ | :---------------------------------------------------------------------------------------------------------------------------------- |
| [:symbols-router:&nbsp;ASUS RT-BE92U](../02_hardware/asus_rt-be92u.md#physical-ethernet-ports)       | -      | `192.168.50.1`                           | `RT-BE92U-FAF0` | ![Asus RT-BE92U status](https://uptime.rac3r4life.online/api/badge/126/status?label=){ style='vertical-align: middle;' }  | Main Gateway, NTP Master, DHCP Server                                                                                               |
| [:symbols-server:&nbsp;Pi 4B Server](../02_hardware/pi_4b_server.md#network-configuration)           | VLAN50 | `192.168.50.2`                           | `pi-server`     | ![Pi 4B Server status](https://uptime.rac3r4life.online/api/badge/120/status?label=){ style='vertical-align: middle;' }   | DNS Secondary _([Technitium](../03_services/technitium.md) cluster)_, [CUPS](../03_services/cups_print_server.md)                   |
| [:symbols-server:&nbsp;Pi Zero 2W Server](../02_hardware/pi_zero_2w_server.md#network-configuration) | VLAN50 | `192.168.50.3`                           | `pi-zero`       | ![Pi Zero Server status](https://uptime.rac3r4life.online/api/badge/121/status?label=){ style='vertical-align: middle;' } | Caddy reverse proxy server for local domain names                                                                                   |
| [:symbols-server-nas:&nbsp;ZimaOS NAS](../02_hardware/zimaos_nas.md#network-configuration)           | VLAN50 | `192.168.50.4`                           | `ZimaOS-NAS`    | ![ZimaOS NAS status](https://uptime.rac3r4life.online/api/badge/122/status?label=){ style='vertical-align: middle;' }     | Primary Ethernet connection _(`eth0`)_                                                                                              |
| [:symbols-server-nas:&nbsp;ZimaOS NAS](../02_hardware/zimaos_nas.md#network-configuration)           | VLAN50 | `192.168.50.5`                           | `ZimaOS-NAS`    | ![ZimaOS NAS status](https://uptime.rac3r4life.online/api/badge/123/status?label=){ style='vertical-align: middle;' }     | Secondary Ethernet Connection _(`eth1`)_                                                                                            |
| [:symbols-layers:&nbsp;Debian Server](../02_hardware/debian_server.md#network-configuration)         | VLAN50 | `192.168.50.6`                           | `debian-vm`     | ![Debian Server status](https://uptime.rac3r4life.online/api/badge/119/status?label=){ style='vertical-align: middle;' }  | DNS Primary _([Technitium](../03_services/technitium.md) cluster)_, VM on [ZimaOS NAS](../02_hardware/zimaos_nas.md#virtualization) |
| [:symbols-router:&nbsp;ASUS RT-AX55](../02_hardware/asus_rt-ax55.md#physical-ethernet-ports)         | VLAN50 | `192.168.50.243`                         | `RT-AX55-1360`  | ![Asus RT-AX55 status](https://uptime.rac3r4life.online/api/badge/127/status?label=){ style='vertical-align: middle;' }   | AiMesh Node _(Backhaul)_                                                                                                            |
| [:symbols-globe:&nbsp;Hitron Modem](../02_hardware/hitron_modem.md#network-configuration)            | -      | `192.168.100.1`                          | `-`             | ![Hitron Modem status](https://uptime.rac3r4life.online/api/badge/158/status?label=){ style='vertical-align: middle;' }   | WAN Connection for [ASUS RT-BE92U](../02_hardware/asus_rt-be92u.md#wan-connection)                                                  |

## :symbols-monitor-smartphone:&ensp;Key Clients

| Device                                                                                                        | VLAN   | IP Address { data-sort-method="dotsep" } | Hostname           | Status { data-sort-method="none" }                                                                                       | Role / Notes { data-sort-method="none" }                                            |
| :------------------------------------------------------------------------------------------------------------ | :----- | :--------------------------------------- | :----------------- | :----------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------- |
| [:symbols-pc-case:&nbsp;Ben's Desktop](../02_hardware/bens_desktop.md#network-configuration)                  | VLAN50 | `192.168.50.10`                          | `bens-workstation` | ![Ben's Desktop status](https://uptime.rac3r4life.online/api/badge/160/status?label=){ style='vertical-align: middle;' } | Custom built desktop PC, Fedora Linux _(`enp7s0`)_                                  |
| [:symbols-pc-case:&nbsp;Ben's Desktop](../02_hardware/bens_desktop.md#network-configuration)                  | VLAN50 | `192.168.50.11`                          | `bens-workstation` | ![Ben's Desktop status](https://uptime.rac3r4life.online/api/badge/162/status?label=){ style='vertical-align: middle;' } | Custom built desktop PC, Fedora Linux _(`wlp6s0`)_                                  |
| [:symbols-pc-case:&nbsp;Rob's Desktop](../02_hardware/robs_desktop.md#network-configuration)                  | VLAN50 | `192.168.50.12`                          | `rob-desktop`      | ![Rob's Desktop status](https://uptime.rac3r4life.online/api/badge/205/status?label=){ style='vertical-align: middle;' } | Windows 11 desktop PC, Ethernet                                                     |
| [:symbols-pc-case:&nbsp;Rob's Desktop](../02_hardware/robs_desktop.md#network-configuration)                  | VLAN50 | `192.168.50.13`                          | `rob-desktop`      | ![Rob's Desktop status](https://uptime.rac3r4life.online/api/badge/206/status?label=){ style='vertical-align: middle;' } | Windows 11 desktop PC, Wi-Fi                                                        |
| [:symbols-laptop-minimal:&nbsp;Ben's Laptop](../02_hardware/bens_laptop.md#network-configuration)             | VLAN50 | `192.168.50.20`                          | `ben-laptop`       | ![Ben's Laptop status](https://uptime.rac3r4life.online/api/badge/161/status?label=){ style='vertical-align: middle;' }  | ThinkPad X1 Yoga, Fedora Linux                                                      |
| [:symbols-laptop-minimal:&nbsp;Rob's Laptop](../02_hardware/robs_laptop.md#network-configuration)             | VLAN50 | `192.168.50.16`                          | `ems1`             | ![Rob's Laptop status](https://uptime.rac3r4life.online/api/badge/208/status?label=){ style='vertical-align: middle;' }  | Asus TUF Gaming Laptop, Windows 11, Ethernet                                        |
| [:symbols-laptop-minimal:&nbsp;Rob's Laptop](../02_hardware/robs_laptop.md#network-configuration)             | VLAN50 | `192.168.50.17`                          | `ems1`             | ![Rob's Laptop status](https://uptime.rac3r4life.online/api/badge/209/status?label=){ style='vertical-align: middle;' }  | Asus TUF Gaming Laptop, Windows 11, Wi-Fi                                           |
| [:symbols-printer-3d-nozzle:&nbsp;Kacey 3D-Printer](../02_hardware/kacey_3d-printer.md#network-configuration) | VLAN50 | `192.168.50.15`                          | `k1c-a71e`         | ![Kacey status](https://uptime.rac3r4life.online/api/badge/169/status?label=){ style='vertical-align: middle;' }         | Creality K1C 3D-printer                                                             |
| [:symbols-server:&nbsp;Ras-Pi 4B Server](../02_hardware/pi_4b_server.md#network-configuration)                | VLAN53 | `192.168.53.2`                           | `pi-server`        | ![Pi 4B Server status](https://uptime.rac3r4life.online/api/badge/131/status?label=){ style='vertical-align: middle;' }  | Bridge to VLAN53 for [Home Assistant](../03_services/home_assistant.md) _(`wlan0`)_ |

## :symbols-globe-sync:&ensp;Dynamic DNS Providers

| Provider                                  | Server                                                                        | FQDN                            | TLS Certificate                         | Certificate Expire { data-sort-method="date" }                                                                    | Status { data-sort-method="none" }                                                                              |
| :---------------------------------------- | :---------------------------------------------------------------------------- | :------------------------------ | :-------------------------------------- | :---------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------- |
| :symbols-square-terminal:&nbsp;addr.tools | [:symbols-router:&nbsp;ASUS RT-BE92U](../02_hardware/asus_rt-be92u.md#native) | <https://rac3r4life.myaddr.dev> | :brands-lets-encrypt:&nbsp;Lets Encrypt | ![Cert expire](https://uptime.rac3r4life.online/api/badge/170/cert-exp?label=){ style='vertical-align: middle;' } | ![DDNS status](https://uptime.rac3r4life.online/api/badge/116/status?label=){ style='vertical-align: middle;' } |

## :symbols-waypoints:&ensp;VPN Servers / Clients

**WireGuard @ ASUS Router**&ensp;`10.6.0.0/24`&ensp;![WireGuard status badge](https://uptime.rac3r4life.online/api/badge/114/status?label=){ style='vertical-align: middle;' }

| Client                                     | CIDR { data-sort-method="dotsep" } | DNS Servers { data-sort-method="dotsep" } | Endpoint                      |
| :----------------------------------------- | :--------------------------------- | :---------------------------------------- | :---------------------------- |
| :symbols-smartphone:&nbsp;Ben's-Phone      | `10.6.0.2/32`                      | `192.168.50.6` `192.168.50.2`             | `rac3r4life.myaddr.dev:41820` |
| :symbols-laptop-minimal:&nbsp;Ben's-Laptop | `10.6.0.3/32`                      | `192.168.50.6` `192.168.50.2`             | `rac3r4life.myaddr.dev:41820` |
| :symbols-smartphone:&nbsp;Rob's-Phone      | `10.6.0.4/32`                      | `10.6.0.1`                                | `rac3r4life.myaddr.dev:41820` |
| :symbols-laptop-minimal:&nbsp;Rob's-Laptop | `10.6.0.5/32`                      | `10.6.0.1`                                | `rac3r4life.myaddr.dev:41820` |

**WireGuard @ ZimaOS NAS**&ensp;`10.8.0.0/24`&ensp;![WireGuard status badge](https://uptime.rac3r4life.online/api/badge/210/status?label=){ style='vertical-align: middle;' }

| Client                                   | CIDR { data-sort-method="dotsep" } | DNS Servers { data-sort-method="dotsep" } | Endpoint                      |
| :--------------------------------------- | :--------------------------------- | :---------------------------------------- | :---------------------------- |
| :symbols-smartphone:&nbsp;ben-phone      | `10.8.0.2/32`                      | `10.8.0.1`                                | `rac3r4life.myaddr.dev:51820` |
| :symbols-laptop-minimal:&nbsp;ben-laptop | `10.8.0.3/32`                      | `10.8.0.1`                                | `rac3r4life.myaddr.dev:51820` |
| :symbols-smartphone:&nbsp;rob-phone      | `10.8.0.4/32`                      | `10.8.0.1`                                | `rac3r4life.myaddr.dev:51820` |
| :symbols-laptop-minimal:&nbsp;rob-laptop | `10.8.0.5/32`                      | `10.8.0.1`                                | `rac3r4life.myaddr.dev:51820` |

---

<div class="grid cards" markdown>

-   :symbols-hash:{ .lg .middle }&emsp;**MAC Addresses**

    ---

    [MAC Address Tables](mac_address_tables.md){ .md-button }

-   :symbols-diagram-flow-horizontal:{ .lg .middle }&emsp;**Network Diagrams**

    ---

    [Logical Diagram](logical_diagram.md){ .md-button }&emsp;[Physical Diagram](physical_diagram.md){ .md-button }

</div>

<div class="grid cards" markdown>

-   :symbols-tornado:{ .lg .middle }&emsp;**Disaster Recovery**

    ---

    [Disaster Recovery Plan](disaster_recovery_plan.md){ .md-button }

-   :symbols-ethernet-port-shield:{ .lg .middle }&emsp;**Network Security**

    ---

    [Network Security Policy](network_security_policy.md){ .md-button }

</div>
