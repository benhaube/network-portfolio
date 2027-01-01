---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

title: Index
icon: symbols/list
hide:
  - toc
---

![Material Design file-document-multiple customized icon](assets/icons/logo.svg){ width=200 }

# Network Documentation & Portfolio

[About Me&ensp;:symbols-user-question-mark:](about.md){ .md-button .md-button--primary }&emsp;[Contact Me&ensp;:symbols-send:](mailto:ben@haube-pereira.com){ .md-button .md-button--primary }

---

## :symbols-chevrons-left-right-ellipsis:&ensp;Infrastructure

!!! links inline end "Extra Links"

    :symbols-tag:&ensp;**Tag Index**

    :    An index of tags relevant to the network infrastructure.

        [Infrastructure Tags&ensp;:symbols-tags:](01_infrastructure/tags.md){ .md-button }

[:symbols-tornado:&ensp;Disaster Recovery Plan](01_infrastructure/disaster_recovery_plan.md)
: Ensuring **HA** for critical network services and providing a clear path to data restoration for stateful services in the event of hardware failure or data corruption.

[:symbols-binary:&ensp;IP Address Management](01_infrastructure/ip_address_management.md)
: This page contains information about IPAM, VPNs, and VLANs encompassed by the LAN.

[:symbols-hash:&ensp;MAC Address Tables](01_infrastructure/mac_address_tables.md)
: This page contains tables organizing devices on the LAN and their hardware MAC addresses.

[:symbols-ethernet-port-shield:&ensp;Network Security Policy](01_infrastructure/network_security_policy.md) 
: This infrastructure operates on the _Principle of Least Privilege_. No device or service is granted more network access than is strictly required for its primary function. Security is maintained through physical isolation, logical segmentation, and encrypted transit.

[:symbols-diagram-flow-horizontal:&ensp;Logical Diagram](01_infrastructure/logical_diagram.md)
: A _Mermaid.js_ flowchart focusing on servers, services, and their connections.

[:symbols-diagram-flow-horizontal:&ensp;Physical Diagram](01_infrastructure/physical_diagram.md)
: A _Mermaid.js_ flowchart focusing on physical devices and their connections.

---

## :symbols-circuit-board:&ensp;Hardware

!!! links inline end "Extra Links"

    :symbols-tag:&ensp;**Tag Index**

    :    An index of tags relevant to the network's hardware.

        [Hardware Tags&ensp;:symbols-tags:](02_hardware/tags.md){ .md-button }

[:symbols-router:&ensp;ASUS RT-BE92U](02_hardware/asus_rt-be92u.md)
: The main wireless router and firewall for the LAN. Located next to the 10-inch server rack in the living room on the main floor. The standard firmware has been replaced with [Asuswrt-Merlin](https://www.asuswrt-merlin.net/){ external-link }, a more powerful option that retains the standard ASUS features / UI and adds a lot of great features and capabilities.

[:symbols-router:&ensp;ASUS RT-AX55](02_hardware/asus_rt-ax55.md)
: A secondary router located on the stationary printer cart in the office upstairs, acting as an "_AiMesh_" node to expand Wi-Fi coverage to the upper levels. All settings and firmware updates are managed through the main router's Web-UI.

[:symbols-pc-case:&ensp;Ben's Workstation](02_hardware/bens_desktop.md) 
: Ben's main workstation PC located at his desk in the office upstairs. Connected to the LAN through the [TP-Link Switch](02_hardware/tp-link_switch.md#port-map){ data-preview }.

[:symbols-laptop-minimal:&ensp;Ben's Laptop](02_hardware/bens_laptop.md)
: Ben's main laptop PC, a ThinkPad X1 Yoga, used primarily for getting work done on-the-go. A mobile device connected to the Trusted Wi-Fi network _([SSID: `Home`](02_hardware/asus_rt-be92u.md#wi-fi-networks){ data-preview })_.

[:symbols-smartphone:&ensp;Ben's Smartphone](02_hardware/bens_smartphone.md)
: Ben's main mobile device. A Google Pixel 9 Pro connected to the Trusted Wi-Fi network _([SSID: `Home`](02_hardware/asus_rt-be92u.md#wi-fi-networks){ data-preview })_.

[:symbols-layers:&ensp;Debian Server](02_hardware/debian_server.md)
: The primary DNS server in the [Technitium](03_services/technitium.md#deployment-details){ data-preview } cluster. It is a VM hosted on the rack-mounted [ZimaOS NAS](02_hardware/zimaos_nas.md#virtualization){ data-preview }.

[:symbols-globe:&ensp;Hitron Modem](02_hardware/hitron_modem.md)
: The DOCSIS 3.1 cable modem that communicates with the ISP _([Xfinity](https://www.xfinity.com/overview){ external-link })_. Located in the 10-inch server rack.

[:symbols-printer-3d-nozzle:&ensp;Kacey 3D-Printer](02_hardware/kacey_3d-printer.md) 
: The Creality K1C 3D-printer located in the office upstairs, and connected to the LAN through 2.4 GHz Wi-Fi _([SSID: `Home`](02_hardware/asus_rt-be92u.md#wi-fi-networks){ data-preview })_. Affectionately, named 'Kacey' as a play on the model name, K1C.

[:symbols-server:&ensp;Pi 4B Server](02_hardware/pi_4b_server.md)
: The secondary DNS server in the [Technitium](03_services/technitium.md#deployment-details){ data-preview } cluster, a CUPS print server, a Home Assistant server, and host for other [Docker](https://www.docker.com/){ external-link } containers. Located next to the Ai-Mesh node on the stationary printer cart in the office upstairs, and connected to the LAN through the [TP-Link Switch](02_hardware/tp-link_switch.md#port-map){ data-preview }.

[:symbols-server:&ensp;Pi Zero 2W Server](02_hardware/pi_zero_2w_server.md) 
: A tiny, low-power server acting as a dedicated as Caddy _reverse-proxy_, giving unique `.internal` FQDNs to services hosted on the LAN. Located on the stationary printer cart in the office upstairs, and connected to the LAN via 2.4 GHz Wi-Fi _([SSID: `Home`](02_hardware/asus_rt-be92u.md#wi-fi-networks){ data-preview })_.

[:symbols-pc-case:&ensp;Rob's Workstation](02_hardware/robs_desktop.md) 
: Rob's main workstation PC located at his desk in the office upstairs. Connected to the LAN through the [TP-Link Switch](02_hardware/tp-link_switch.md#port-map){ data-preview }.

[:symbols-laptop-minimal:&ensp;Rob's Laptop](02_hardware/robs_laptop.md) 
: Rob's laptop PC, an ASUS TUF Gaming laptop, used for work and gaming. A mobile device primarily connected to the Trusted Wi-Fi network _([SSID: `Home`](02_hardware/asus_rt-be92u.md#wi-fi-networks){ data-preview })_. However, sometimes it has a 2.5 Gb/s Ethernet connection through the [Ugreen Switch](02_hardware/ugreen_switch.md#port-map){ data-preview }.

[:symbols-smartphone:&ensp;Rob's Smartphone](02_hardware/robs_phone.md)
: Rob's main mobile device. A Samsung Galaxy S25+ connected to the Trusted Wi-Fi network _([SSID: `Home`](02_hardware/asus_rt-be92u.md#wi-fi-networks){ data-preview })_.

[:symbols-ethernet-port:&ensp;TP-Link LiteWave Switch](02_hardware/tp-link_litewave_switch.md)
: A gigabit desktop switch _(5-port)_ distributing Ethernet connections to devices in the TV stand in the living room. Located on the back of the TV stand, attached with Velcro.

[:symbols-ethernet-port:&ensp;TP-Link Switch](02_hardware/tp-link_switch.md)
: A gigabit desktop switch _(5-port)_ distributing Ethernet connections to devices in the office. It is located on the floor underneath the stationary printer cart.

[:symbols-ethernet-port:&ensp;Ugreen Switch](02_hardware/ugreen_switch.md)
: A rack-mounted 2.5 gigabit switch in the living room with a 10 Gb/s SFP+ uplink to the router, distributing Ethernet connections to the devices in the 10-inch server rack with extra ports available for future network expansion.

[:symbols-server-nas:&ensp;ZimaOS NAS](02_hardware/zimaos_nas.md) 
: The primary rack-mounted NAS server & VM host for the LAN. With a [ZimaBoard 2 1664](https://www.zimaspace.com/products/single-board2-server?utm_source=head&utm_medium=menu){ external-link } as the "beating heart," it is the most powerful server on the LAN. With an _x86-64_ Intel N150 CPU and 16 GB of LPDDR5 _(4800 MHz)_ RAM. Located in the 10-inch server rack in the living room on the main floor. It has two 2.5 Gb/s Ethernet NICs connected through the [Ugreen Switch](02_hardware/ugreen_switch.md#port-map){ data-preview }.

---

## :symbols-cloud:&ensp;Services

!!! links inline end "Extra Links"

    :symbols-tag:&ensp;**Tag Index**

    :    An index of tags relevant to the network services.

        [Services Tags&ensp;:symbols-tags:](03_services/tags.md){ .md-button }

[:services-apprise:&ensp;Apprise Server](03_services/apprise.md)
: Apprise provides one consistent notification interface for your apps, automation, and infrastructure. Generate an Apprise URL, send it through the API or core library, and deliver notifications to a large number of supported services.

[:services-arcane:&ensp;Arcane](03_services/arcane.md)
: Modern Docker management, designed for everyone. A comprehensive set of tools to handle every aspect of your container infrastructure.

[:services-authentik:&ensp;Authentik](03_services/authentik.md)
: An open-source Identity Provider for modern SSO. It supports SAML, OAuth2 / OIDC, LDAP, RADIUS, and more, designed for self-hosting from small labs to large production clusters.

[:services-beszel:&ensp;Beszel](03_services/beszel.md)
: A lightweight server monitoring hub with historical data, docker stats, and alerts. Includes the **"Hub"** container _(the main server)_ and **"Agent"** containers for connecting other servers to the hub.

[:services-caddy:&ensp;Caddy](03_services/caddy.md)
: Lightweight, open-source Web server written in Go. Used as a _reverse-proxy_ for creating unique domains for locally hosted services.

[:symbols-refresh-cw-clock:&nbsp;Chrony](03_services/chrony.md)
: A versatile implementation of the Network Time Protocol. It can synchronize the system clock with NTP servers, reference clocks _(e.g. GPS receiver)_, and manual input using wristwatch and keyboard.

[:services-clamav:&ensp;ClamAV Dashboard](03_services/clamav_dashboard.md)
: Anti-virus security dashboard for **ZimaOS** with automatic disk discovery, scan progress, history and confirmed quarantine actions.

[:services-cloudflare-zero-trust:&ensp;Cloudflared](03_services/cloudflared.md)
: Contains the command-line client for Cloudflare Tunnel, a tunneling daemon that proxies traffic from the Cloudflare network to your origins. This daemon sits between Cloudflare network and your origin.

[:services-couchdb:&ensp;CouchDB](03_services/couchdb.md)
: Seamless multi-primary syncing database with an intuitive HTTP / JSON API, designed for reliability.

[:symbols-printer:&ensp;CUPS](03_services/cups_print_server.md)
: A standards-based, open-source printing system for Linux and other Unix-like operating systems.

[:symbols-globe-sync:&ensp;DDNS](03_services/ddns.md)
: A networking service that automatically maps a static domain name _(FQDN)_ to a dynamic public IP address. On this LAN, the DDNS service is provided by [addr.tools](https://addr.tools){ external-link }.

[:services-degoog:&ensp;Degoog](03_services/degoog.md)
: A self-hosted search engine aggregator with a comprehensive plugin / extension system.

[:brands-docker:&ensp;Docker Proxy](03_services/docker-proxy.md)
: This is a security-enhanced proxy for the Docker Socket. Giving access to your Docker socket could mean giving root access to your host, or even to your whole swarm, but some services require hooking into that socket to react to events, etc. Using this proxy lets you block anything you consider those services should not do.

[:services-dockge:&ensp;Dockge](03_services/dockge.md) 
: A fancy, easy-to-use, and reactive self-hosted Docker Compose stack-oriented manager.

[:brands-f1:&ensp;F1 Replay Timing](03_services/f1_replay_timing.md) 
: Visualization of real-time track data and telemetry synced to F1 live and replays.

[:services-fluidd:&ensp;Fluidd](03_services/fluidd.md)
: A free and open-source Klipper web interface for managing your 3D-printer.

[:services-gitea:&ensp;Gitea](03_services/gitea.md) 
: Painless, self-hosted, all-in-one software development service. Including Git hosting, code review, team collaboration, package registry and CI/CD.

[:services-glance:&ensp;Glance](03_services/glance.md)
: A self-hosted dashboard built for people who want their information in one place. It focuses on dynamic content updates and seamless integration with external applications.

[:services-glances:&ensp;Glances](03_services/glances.md)
: Glances an Eye on your system. A `top` / `htop` alternative for GNU / Linux, BSD, Mac OS and Windows operating systems.

[:services-globalping:&ensp;Globalping Probe](03_services/globalping-probe.md)
: Globalping allows anyone to run networking commands such as `ping`, `traceroute`, `dig`, and `mtr` on probes distributed around the globe. Gain insights into your network routing from any location in the world! Troubleshoot anycast issues, monitor CDN and DNS performance, perform uptime monitoring, and build your own network tools for personal or public use.

[:services-gotify-notification:&ensp;Gotify](03_services/gotify.md)
: A simple server for sending and receiving messages in real-time per WebSocket.

[:services-healthchecks:&ensp;Healthchecks](03_services/healthchecks.md)
: Healthchecks is a cron job monitoring service. It listens for HTTP requests and email messages _("pings")_ from your cron jobs and scheduled tasks _("checks")_. When a ping does not arrive on time, Healthchecks sends out alerts.

[:services-home-assistant:&ensp;Home Assistant](03_services/home_assistant.md)
: Open-source home automation that puts local control and privacy first. Powered by a worldwide community of tinkerers and DIY enthusiasts.

[:services-homebox:&ensp;Homebox](03_services/homebox.md) 
: Homebox is the inventory and organization system built for the home user! With a focus on simplicity and ease of use, Homebox is the perfect solution for your home inventory, organization, and management needs.

[:services-immich:&ensp;Immich](03_services/immich.md)
: High performance self-hosted photo and video management solution.

[:services-it-tools:&ensp;IT-Tools](03_services/it-tools.md)
: Handy tools for network administrators and developers.

[:brands-matter:&ensp;Matter Server](03_services/matter_server.md)
: The **Open Home Foundation** Matter Server serves as the foundation to provide Matter support to [Home Assistant](03_services/home_assistant.md), but its universal approach makes it suitable to be used in other projects too.

[:symbols-api:&ensp;Moonraker](03_services/moonraker.md)
: Moonraker is a Python 3 based web server that exposes APIs with which client applications may use to interact with the 3D printing firmware, [Klipper](https://www.klipper3d.org/){ external-link }.

[:symbols-refresh-cw-cog:&ensp;Nebula-Sync](03_services/nebula-sync.md)
: Synchronize configuration between multiple [Pi-hole](https://pi-hole.net){ external-link } instances.

[:services-netalertx:&ensp;NetAlertX](03_services/netalertx.md)
: Centralized network visibility and continuous asset discovery. Monitor devices, detect change, and stay aware across distributed networks.

[:services-nextcloud:&ensp;Nextcloud](03_services/nextcloud.md)
: Self-hosted cloud storage and collaboration platform.

[:symbols-folder-tree:&ensp;NFS](03_services/nfs.md) 
: Allows remote hosts to mount file systems over a network and interact with those file systems as though they are mounted locally. This enables system administrators to consolidate resources onto centralized servers on the network.

[:services-nginx:&ensp;Nginx](03_services/nginx.md)
: The world's most popular Web Server, high performance Load Balancer, Reverse Proxy, API Gateway and Content Cache.

[:services-ntop:&ensp;ntopng](03_services/ntopng.md)
: A web-based network traffic monitoring application released under GPLv3. It is the new incarnation of the original ntop written in 1998, and now revamped in terms of performance, usability, and features.

[:services-openspeedtest:&ensp;OpenSpeedTest](03_services/openspeedtest.md)
: A free & open-source HTML5 network performance estimation tool.

[:services-peanut:&ensp;PeaNUT](03_services/peanut.md)
: A tiny dashboard for network UPS tools. PeaNUT is a user-friendly UI that can monitor UPS devices connected to your network via NUT, view real-time statistics and status of UPS devices, execute commands on UPS devices, and provide API access for integration with other tools.

[:services-pi-hole:&ensp;Pi-hole](03_services/pi-hole.md)
: A DNS sinkhole that protects your devices from unwanted content without installing any client-side software.

[:services-portainer:&ensp;Portainer-EE](03_services/portainer.md)
: A lightweight service delivery platform for containerized applications.

[:services-portracker:&ensp;Portracker](03_services/portracker.md)
: A self-hosted, real-time port monitoring and discovery tool.

[:symbols-screen-share:&ensp;RDP](03_services/rdp.md)
: KRDP is a Remote Desktop Protocol server implementation for the KDE Plasma desktop environment and Wayland-based systems. It enables remote access to a Wayland desktop session using standard RDP clients, leveraging modern Linux desktop technologies including PipeWire for screen capture, XDG Desktop Portals for compositor integration, and FreeRDP for protocol implementation.

[:symbols-folder-tree:&ensp;SMB](03_services/smb.md)
: Samba is an open-source software suite that has, since 1992, provided file and print services to all manner of SMB / CIFS clients, including the numerous versions of Microsoft Windows operating systems.

[:services-spoolman:&ensp;Spoolman](03_services/spoolman.md)
: Spoolman is a self-hosted web service designed to help you efficiently manage your 3D printer filament spools and monitor their usage. It acts as a centralized database that seamlessly integrates with popular 3D printing software like **OctoPrint** and **Klipper / Moonraker**. When connected, it automatically updates spool weights as printing progresses, giving you real-time insights into filament usage.

[:symbols-square-terminal:&ensp;SSH](03_services/ssh.md)
: Provides secure encrypted communications between two untrusted hosts over an insecure network.

[:services-syncthing-alt:&ensp;Syncthing](03_services/syncthing.md)
: Syncthing is a continuous file synchronization program. It synchronizes files between two or more computers.

[:services-technitium:&ensp;Technitium](03_services/technitium.md)
: An open-source authoritative as well as recursive DNS server that can be used for self hosting a DNS server for privacy & security.

[:symbols-square-terminal:&ensp;ttydBridge](03_services/ttydbridge.md)
: A "bridge" to the host environment, allowing you to easily use the host terminal in your browser.

[:services-uptime-kuma:&ensp;Uptime Kuma](03_services/uptime_kuma.md)
: A fancy self-hosted monitoring tool.

[:services-wireguard:&ensp;WireGuard Server](03_services/wireguard_server.md)
: An extremely simple yet fast and modern VPN that utilizes state-of-the-art cryptography.

[:services-youtube-dl:&ensp;yt-dlp Web-UI](03_services/yt-dlp_web-ui.md)
: High performance extendable Web-UI and RPC server for `yt-dlp` with low impact on resources.

---

## :symbols-arrow-right-left:&ensp;Change Management

[:symbols-chevrons-left-right-ellipsis:&ensp;Reverse Proxy & DNS Routing](04_change_management/reverse-proxy.md)
: Preparing the [Pi Zero 2W Server](02_hardware/pi_zero_2w_server.md) to be a [Caddy](03_services/caddy.md) reverse proxy server to give unique FQDNs to services hosted on the LAN.

[:symbols-globe-code:&ensp;DNS Migration](04_change_management/dns_migration.md) 
: Preparing to migrate from [Pi-hole](03_services/pi-hole.md) to [Technitium](03_services/technitium.md) for DNS queries on the LAN.

---

## :symbols-tux:&ensp;Linux Tutorials

!!! links inline end "Extra Links"

    :symbols-tag:&ensp;**Tag Index**

    :    An index of relevant tags.

        [Linux Tutorials Tags&ensp;:symbols-tags:](linux_tutorials/tags.md){ .md-button }

    :symbols-square-terminal:&ensp;**My Favorite Bash Aliases**

    :    Here is an aggregated list of Bash terminal aliases that I find useful in my daily workflow.

        [My Bash Aliases&ensp;:symbols-square-terminal:](linux_tutorials/my_bash_aliases.md){ .md-button }

[:symbols-rotate-cw-clock:&ensp;Automatic Updates for Debian Servers](linux_tutorials/configure_unattended-upgrades.md)
: How to install and configure the `unattended-upgrades` package on your Debian server to enable automatic updates. This tutorial will help you configure Systemd timers, custom origin settings, email notifications, automatic reboot scheduling, and dedicated logging to monitor all upgrade activity.

[:symbols-svg:&ensp;Convert an SVG to Data URI](linux_tutorials/svg_to_uri.md) 
: How to convert an SVG into a data URI for use in HTML pages and CSS stylesheets.

[:symbols-hard-drive-lock:&ensp;Decrypt LUKS with TPM2](linux_tutorials/unlock_luks_tpm2.md) 
: How to unlock your encrypted LUKS2 volumes with the TPM2 when the system boots.

[:symbols-square-terminal:&ensp;Defining Bash Aliases](linux_tutorials/define_bash_aliases.md) 
: How to define Bash terminal aliases in their own file to avoid a cluttered `.bashrc` file. The methodology is different on  Debian and RHEL / Fedora based Linux distributions.

[:symbols-image-play:&ensp;Immich Slideshow for Nest Hub](linux_tutorials/immich_slideshow_for_nest_hub.md)
: How to replace the Google Photos slideshow on the Nest Hub with an Immich slideshow utilizing an `immich-frame` container and [Home Assistant](03_services/home_assistant.md) with Google Cast.

[:symbols-file-badge:&ensp;Self-Signed Certificates](linux_tutorials/self-signed_certificates.md)
: How to generate self-signed SSL certificates for use in testing, development, and internal web servers.

[:brands-freecad:&ensp;Setup FreeCAD Thumbnails](linux_tutorials/freecad_thumbnails.md)
: A step-by-step tutorial showing how to set up file thumbnails for FreeCAD project files. This method works for both GNOME's Nautilus and KDE Plasma's Dolphin file managers.

[:symbols-message-square-dot:&ensp;Setup SSH Login Notification](linux_tutorials/setup_ssh_login_notification.md) 
: How to set up an email and push notification delivered to your inbox every time a new SSH session is established; utilizing a Bash script, `msmtp` and `pam_exec.so`, and a Gotify server.

---

## :symbols-printer-3d-nozzle:&ensp;3D Printing

!!! links inline end "Extra Links"

    :symbols-axis-3d:&ensp;**Check out my 3D Models!**

    :    All of my 3D models are published to Printables, and shared with the GPLv3 open-source license. Every model has STEP and FreeCAD files included for easy editing.

        [Printables&ensp;:brands-printables:](https://www.printables.com/@rac3r4life){ .md-button }

[:symbols-air-vent:&ensp;Bento Box 2.1 Mod](3d_printing/bento_box.md)
: Adding a HEPA & activated carbon based air scrubber for the chamber; reducing harmful PM2.5 particulate matter and VOCs emitted during prints. The air scrubber uses two 5015 blower fans connected with a splitter to the spare 2-pin, 24V fan header on the printer's motherboard.

[:symbols-settings:&ensp;Manual Bed Leveling Mod](3d_printing/k1_bed_level_knobs.md) 
: Installing a bed leveling modification on the [Creality K1C](02_hardware/kacey_3d-printer.md).

[:symbols-printer-3d-nozzle-brush:&ensp;Nozzle Cleaning Macro](3d_printing/manual_nozzle_cleaning_macro.md) 
: Enabling a custom g-code macro I wrote for manually cleaning the nozzle with a silicone brush.

[:brands-prowiper:&ensp;PROWIPER^&copy;^ Mod](3d_printing/prowiper_mod.md) 
: Installing the PROWIPER^&copy;^ Mod, and editing the required g-code on the [Creality K1C](02_hardware/kacey_3d-printer.md).
