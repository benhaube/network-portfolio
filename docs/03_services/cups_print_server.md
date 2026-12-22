---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: symbols/printer
title: CUPS
subtitle: Open Print Server
description: A standards-based, open-source printing system for Linux and other Unix-like operating systems.
tags:
  - Active
  - Native
  - Printing
  - Service
hide:
  - toc
---

![Lucide printer icon](../assets/icons/printer.svg){ width=200 }

# CUPS

_Open Print Server_

[GitHub&ensp;:brands-github:](https://github.com/OpenPrinting/cups){ .md-button .md-button--primary }&emsp;[Documentation&ensp;:symbols-files:](https://openprinting.github.io/cups/#DOCUMENTATION){ .md-button .md-button--primary }

---

![CUPS Administration](../assets/screenshots/cups-admin.png){ width=400 align=right .on-glb }

## :symbols-info:&ensp;Overview

A standards-based, open-source printing system for Linux and other Unix-like operating systems.

![status badge](https://uptime.rac3r4life.online/api/badge/101/status){ style='vertical-align: middle;' }&ensp;![uptime badge](https://uptime.rac3r4life.online/api/badge/101/uptime){ style='vertical-align: middle;' }&ensp;![release badge](https://img.shields.io/debian/v/cups/stable?label=Release&color=0B6FAF){ style='vertical-align: middle;' }

**Port(s)**

- `631`
{ .no-bullets }

**URL / Access**

-   :symbols-settings:&ensp;CUPS Settings
{ .no-bullets }
    - <https://192.168.50.2:631>
-   :symbols-printer-plus:&ensp;Printer URL
{ .no-bullets }
    - `ipp://192.168.50.2:631/printers/Brother_HL-L2300D_series`
    - `dnssd://Brother%20Laser%20Printer%20%40%20pi-server._ipp._tcp.local/cups?uuid=06d625d5-f736-30c6-6315-c20eec2f460e`

**Credentials**

-   [:services-bitwarden:&ensp;Bitwarden](https://vault.bitwarden.com "Bitwarden Web Vault"){ external-link }
{ .no-bullets }
    - Local Network&ensp;:symbols-move-right:&ensp;"CUPS Admin"&emsp;:symbols-info:{ title="Login needed for Administration, but anyone on the local network can print." }

## :symbols-package-search:&ensp;Deployment Details

| Host Device                                                          | Method                          | Container Name | Image | Status { data-sort-method="none" }                                                                               | Port(s) |
| :------------------------------------------------------------------- | :------------------------------ | :------------- | :---- | :--------------------------------------------------------------------------------------------------------------- | :------ |
| [:symbols-server:&nbsp;Pi 4B Server](../02_hardware/pi_4b_server.md) | :symbols-tux:&nbsp;Native Linux | `-`            | `-`   | ![status badge](https://uptime.rac3r4life.online/api/badge/101/status?label=){ style='vertical-align: middle;' } | `631`   |

---

## :symbols-settings:&ensp;Configuration

### :symbols-monitor-arrow-down-corner: Install CUPS Server

1.  Install the `cups` package and its dependencies:

    ``` bash linenums="1"
    sudo apt update
    sudo apt install cups
    ```

2.  Start / Enable the `cups` Systemd service:

    ``` bash linenums="1"
    sudo systemctl enable cups
    sudo systemctl start cups
    ```

3.  Make a backup of the original configuration file, and replace the working config file with the one on this page.
4.  Restart the `cups` Systemd service:

    ``` bash linenums="1"
    sudo systemctl restart cups
    ```

### :symbols-file-cog: Config File

``` apacheconf { .mono-title title="/etc/cups/cupsd.conf" linenums="1" }
--8<-- "cupsd.conf"
```
