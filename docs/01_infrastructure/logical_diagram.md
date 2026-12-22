---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: symbols/diagram-flow-horizontal
title: Logical Diagram
subtitle: Focusing on Servers and Services
description: A Mermaid.js flowchart focusing on servers, services, and their connections.
tags:
  - Diagram
  - Network
  - Router
  - Server
  - Service
  - VLAN
hide:
  - toc
---

![Lucide 'diagram-flow-horizontal' icon](../assets/icons/diagram-flow-horizontal.svg){ width=200 }

# Logical Diagram

_Focusing on Servers and Services_

---

``` mermaid { .pz-ignore }
--8<-- "logical_diagram_legend.mmd"
```

``` mermaid
--8<-- "logical_diagram.mmd"
```

---

<div class="grid cards" markdown>

-   :symbols-tornado:{ .lg .middle }&emsp;**Disaster Recovery**

    ---

    [Disaster Recovery Plan](disaster_recovery_plan.md){ .md-button }

-   :symbols-binary:{ .lg .middle }&emsp;**IP Addresses**

    ---

    [IP Address Management](ip_address_management.md){ .md-button }

</div>

<div class="grid cards" markdown>

-   :symbols-hash:{ .lg .middle }&emsp;**MAC Addresses**

    ---

    [MAC Address Tables](mac_address_tables.md){ .md-button }

-   :symbols-ethernet-port-shield:{ .lg .middle }&emsp;**Network Security**

    ---

    [Network Security Policy](network_security_policy.md){ .md-button }

</div>
