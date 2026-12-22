---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: symbols/ethernet-port
title: Title
subtitle: Subtitle
description: Description
tags:
  - Hardware
  - Infrastructure
  - Network
  - Switch
hide:
  - toc
---

<!-- 
All page title icons on the site have been 
standardized for a uniform aesthetic with
icons that have many different shapes/sizes.

All service icons are 26x26 with a background 
rectangle that has a 4.5x4.5 border radius.
The service icon is sized so there is 2px
padding in the largest dimension.

Lucide icons are 28x28 with a background
rectangle that has a 4.85x4.85 border radius
to match the 26x26 icons. The Lucide icons
are larger to maintain the same 2px padding
while keeping `stroke-width="2"`.
-->

![Page Title Icon](../assets/icons/icon.svg){ width=200 }

# Title

_Subtitle_

[Manual&ensp;:symbols-notebook-text:](../path/to/file){ .md-button .md-button--primary }

---

<!--  
Use a transparent PNG device hero image to
display beside the Device Overview. 
The `.no-shadow` CSS selector removes the 
'box-shadow' that is applied to all other 
`.jpg`/`.jpeg` and `.png` images.
-->

![Switch image](../assets/images/switch.png){ width=400 align=right .no-shadow }

## :symbols-info:&ensp;Physical Overview

Description of switch goes here.

**Power Source**

- :symbols-plug:&ensp;(e.g., Wall wart 12V / 1A)
{ .no-bullets }

**Specs**

-   Throughput
{ .no-bullets }
    - (e.g., 50 Gb/s)
-   Jumbo Frames
{ .no-bullets }
    - Supported / Unsupported
-   Managed
{ .no-bullets }
    - Managed / Unmanaged

### :symbols-map-pin:&ensp;Location

- <!-- material/tags { include: [Location] } -->
{ .no-bullets } 

### :symbols-ethernet-port:&ensp;Port Map

| Port # { data-sort-method="number" } | Connected Device                     | Status { data-sort-method="none" }                                                                             | Color / Type { data-sort-method="none" } | Notes { data-sort-method="none" } |
| :----------------------------------: | :----------------------------------- | :------------------------------------------------------------------------------------------------------------- | :--------------------------------------- | :-------------------------------- |
|                  1                   | :symbols-ethernet-port:&nbsp;_Empty_ | ![status badge](https://uptime.rac3r4life.online/api/badge/1/status?label=){ style='vertical-align: middle;' } | -                                        | -                                 |
|                  2                   | :symbols-ethernet-port:&nbsp;_Empty_ | ![status badge](https://uptime.rac3r4life.online/api/badge/1/status?label=){ style='vertical-align: middle;' } | -                                        | -                                 |
|                  3                   | :symbols-ethernet-port:&nbsp;_Empty_ | ![status badge](https://uptime.rac3r4life.online/api/badge/1/status?label=){ style='vertical-align: middle;' } | -                                        | -                                 |
|                  4                   | :symbols-ethernet-port:&nbsp;_Empty_ | ![status badge](https://uptime.rac3r4life.online/api/badge/1/status?label=){ style='vertical-align: middle;' } | -                                        | -                                 |
|                  5                   | :symbols-ethernet-port:&nbsp;_Empty_ | ![status badge](https://uptime.rac3r4life.online/api/badge/1/status?label=){ style='vertical-align: middle;' } | -                                        | -                                 |
|                  6                   | :symbols-ethernet-port:&nbsp;_Empty_ | ![status badge](https://uptime.rac3r4life.online/api/badge/1/status?label=){ style='vertical-align: middle;' } | -                                        | -                                 |

---

## :symbols-sticky-notes:&ensp;Maintenance & Notes

!!! visual inline "Visual Indicators"

    :symbols-led:&nbsp;**Green LED:** 10/100/1000 Mb/s<br>
    :symbols-led-on:&nbsp;**Flashing:** Activity

!!! warning inline "Troubleshooting"

    Hard reboot required if traffic stalls _(unplug power for 60s)_.
