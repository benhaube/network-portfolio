---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

title: Server Rack Build
date: 
  created: 2026-01-15
  updated: 2026-04-25
authors: 
  - benhaube
draft: false
categories:
  - 3D-Printing
  - Networking
links:
  - 02_hardware/hitron_modem.md
  - 02_hardware/ugreen_switch.md
  - 02_hardware/zimaos_nas.md
pin: false
hide:
  - toc
---

<!-- lint: off document.first-heading-h1 -->

![Custom icon for my server rack made in Inkscape](../assets/icons/10-in-rack.svg){ width=200 }

!!! info "Server Rack Build: Dec, 2025&ensp;:symbols-move-right:&ensp;Jan, 2026"

    **3D-Printed Parts:**

    - RackMate bottom horizontal frame
    - ZimaBoard 2 w/SSD mounting bracket
    - Vented blank plates _(Made with CageMaker PRCG)_
    - 2x 80mm fan bracket _(Made with CageMaker PRCG)_
    - Ugreen UM106X / CM753 mounting bracket _(Made with CageMaker PRCG)_

    [Printables&ensp;:brands-printables:](https://www.printables.com/@rac3r4life/collections/3360495){ .md-button }&emsp;[CageMaker PRCG&ensp;:brands-cagemaker:](https://github.com/WebMaka/CageMakerPRCG){ .md-button }

    **Purchased Parts:**

    - [ZimaBoard 2 1664](../../02_hardware/zimaos_nas.md)
    - [Ugreen UM106X Switch](../../02_hardware/ugreen_switch.md)
    - [Hitron Modem](../../02_hardware/hitron_modem.md)
    - GeeekPi: DeskPi Rack-Mate T0 _(4U - 10" Rack)_
    - One SFP+&ensp;:symbols-move-right:&ensp;10GbE transceiver
    - Two Cat6a Keystone jacks
    - Three GeeekPi 6" Cat6a patch cables
    - Three Monoprice 3' Cat6a patch cables
    - One PCIe 4.0&ensp;:symbols-move-right:&ensp;NVMe add-in card
    - One SK-Hynix 500GB NVMe SSD *(for Docker / VM storage, pulled from [ThinkPad](../../02_hardware/bens_laptop.md) after storage upgrade)*
    - Two Crucial BX500 4TB SATA SSDs in RAID1 _(for mass network attached storage)_
    - One 30 cm SATA extension cable
    - One PWM Fan controller
    - Two server-grade 5000 RPM, 80 mm Arctic PWM fans
    - Black rack screws

    [Amazon List&ensp;:brands-amazon:](https://www.amazon.com/hz/wishlist/ls/4BBKVMBF22TH?ref_=wl_share){ .md-button }

---

## Printing the Parts

![ZimaBoard 2 rack mount 3D-print timelapse](../assets/timelapse/k1_zimaboard2.gif){ width=1018 .on-glb }

![ZimaBoard 2 rack mount drive sleds 3D-print timelapse](../assets/timelapse/k1_harddrive.gif){ width=500 .on-glb }&emsp;![Ugreen switch rack mount 3D-print timelapse](../assets/timelapse/k1_ugreen_switch_optimized.gif){ width=500 .on-glb }

![RackMate bottom frame 3D-print timelapse](../assets/timelapse/k1_bottom-frame.gif){ width=500 .on-glb }&emsp;![Blank plate 3D-print timelapse](../assets/timelapse/k1_rack-panel.gif){ width=500 .on-glb }

![ZimaBoard rack mount #1](../assets/photos/rack-build/zimaboard_frame.jpg){ width=500 .on-glb }&emsp;![ZimaBoard rack mount #2](../assets/photos/rack-build/zimaboard_frame_2.jpg){ width=500 .on-glb }

![ZimaBoard rack mount #3](../assets/photos/rack-build/zimaboard_frame_3.jpg){ width=500 .on-glb }

## Building the Rack

![RackMate build #1](../assets/photos/rack-build/rackmate.jpg){ width=500 .on-glb }&emsp;![RackMate build #2](../assets/photos/rack-build/rackmate_2.jpg){ width=500 .on-glb }

![RackMate build #3](../assets/photos/rack-build/rackmate_3.jpg){ width=500 .on-glb }&emsp;![RackMate build #4](../assets/photos/rack-build/rackmate_4.jpg){ width=500 .on-glb }

![RackMate build #5](../assets/photos/rack-build/rackmate_5.jpg){ width=500 .on-glb }&emsp;![RackMate build #6](../assets/photos/rack-build/rackmate_6.jpg){ width=500 .on-glb }

![RackMate build #7](../assets/photos/rack-build/rackmate_7.jpg){ width=500 .on-glb }&emsp;![RackMate build #8](../assets/photos/rack-build/rackmate_8.jpg){ width=500 .on-glb }

## Final Rack Configuration

![RackMate build final front](../assets/photos/rack-build/rackmate_final.jpg){ width=500 .on-glb }&emsp;![RackMate build final rear](../assets/photos/rack-build/rackmate_final_back.jpg){ width=500 .on-glb }

![RackMate build final front](../assets/photos/rack-build/rackmate_final_2.jpg){ width=500 .on-glb }&emsp;![RackMate build final rear](../assets/photos/rack-build/rackmate_final_back_2.jpg){ width=500 .on-glb }
