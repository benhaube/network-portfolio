---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: symbols/globe-code
title: DNS Migration
subtitle: From Pi-hole to Technitium
description: A checklist for completing the tasks required to migrate the network's DNS servers from PiHole to Technitium.
tags:
  - DNS
  - Infrastructure
  - Server
  - Service
hide:
  - toc
---

![Lucide 'globe-code' icon](../assets/icons/globe-code.svg){ width=200 }

# DNS Migration

_From Pi-hole to Technitium_

---

## :symbols-file-text:&ensp;Pre-Migration

1.  **Export Pi-hole Data:**
    - [ ] Run a "Teleporter" backup on your current primary and secondary Pi-holes.
2.  **Document Static Records:**
    - [ ] Note all local DNS records and DHCP reservations _(if Pi-hole is handling DHCP)_.
3.  **Map IP Addresses:**
    - [ ] Primary:&ensp;[:brands-debian:&nbsp;Debian Server](../02_hardware/debian_server.md)&ensp;:symbols-move-right:&ensp;`192.168.50.6`
    - [ ] Secondary:&ensp;[:brands-raspberry-pi:&nbsp;Pi 4B Server](../02_hardware/pi_4b_server.md)&ensp;:symbols-move-right:&ensp;`192.168.50.2`
    - [ ] Tertiary/Failover:&ensp;[:brands-raspberry-pi:&nbsp;Pi Zero 2W Server](../02_hardware/pi_zero_2w_server.md)&ensp;:symbols-move-right:&ensp;`192.168.50.3`

## :symbols-server:&ensp;Server Provisioning

### Debian Server

1.  **Allocate Resources:**
    - [ ] Assign 2 vCPUs and 2 GB RAM to the VM.
2.  **Install Technitium:**
    - [ ] Use the installer script or Docker container.
3.  **Configure Upstream:**
    - [ ] Set Quad9 DoT _(`9.9.9.9:853` and `149.112.112.112:853`)_.
4.  **Import Records:**
    - [ ] Manually add local DNS zones/records from the Pi-hole export.

### Pi 4B Server

1.  **Uninstall Pi-hole:**
    - [ ] Use the command `#!bash sudo pihole uninstall` to remove Pi-hole from the server.
2.  **Install Technitium:**
    - [ ] Match the version running on the Debian VM.
3.  **Set as Secondary:**
    - [ ] Configure identical upstream servers.

## :symbols-refresh-cw-cog:&ensp;Cluster Synchronization

1.  **Enable Clustering:**
    - [ ] Set the Debian VM as the **Master**.
    - [ ] Set the Pi 4B as the **Slave**.
2.  **Verify Sync:**
    - [ ] Ensure local zones and blocklists are appearing on both instances.
3.  **Blocklist Tuning:**
    - [ ] Add your preferred lists _(e.g., [OISD](https://oisd.nl/){ external-link }, [HaGeZi](https://github.com/hagezi/dns-blocklists){ external-link })_ and verify they are enabled on both.

## :symbols-toggle-right:&ensp;Network Cutover

1.  **Update Router DHCP:**
    - [ ] Point DNS 1 to the Debian VM IP.
    - [ ] Point DNS 2 to the Pi 4B IP.
    - [ ] _(Optional)_ Point DNS 3 to the Pi Zero IP.
2.  **Clear Local Caches:**
    - [ ] Flush DNS on your main workstation _(`#!bash resolvectl flush-caches` or `#!bash ipconfig /flushdns`)_.
3.  **Test Resolution:**
    - [ ] Run `#!bash dig @[Primary-IP] google.com` and verify the `SERVER` field.

## :symbols-badge-check:&ensp;Verification & Safety Net

1.  **Check DoT Status:**
    - [ ] Run `#!bash dig @[Primary-IP] +short txt proto.on.quad9.net` to ensure the upstream is encrypted.
2.  **Verify Pi Zero Fallback:**
    - [ ] Temporarily stop the Technitium service on both the VM and Pi 4B. Confirm the Pi Zero takes over resolution.
3.  **Audit Dashboard:**
    - [ ] Monitor the Technitium dashboard for any unexpected `NXDOMAIN` responses or high latency.

---

## :symbols-diagram-flow-horizontal:&ensp;Flowchart

``` mermaid { .pz-ignore }
--8<-- "dns_migration.mmd"
```
