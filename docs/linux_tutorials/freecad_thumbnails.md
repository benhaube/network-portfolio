---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: brands/freecad
title: Setup FreeCAD Thumbnails
subtitle: In the File Manager
description: A step-by-step tutorial showing how to set up file thumbnails for FreeCAD project files. This method works for both GNOME's Nautilus and KDE Plasma's Dolphin file managers.
tags:
  - 3D-Printer
  - Development
  - Linux
  - PC
  - Shell
  - Software
  - Tools
hide:
  - toc
---

![FreeCad icon](../assets/icons/freecad-light.svg#only-light){ width=200 }
![FreeCad icon](../assets/icons/freecad-dark.svg#only-dark){ width=200 }

# Setup FreeCAD Thumbnails

_In the File Manager_

---

## :symbols-info:&ensp;Introduction

![freecad version badge](https://img.shields.io/flathub/v/org.freecad.FreeCAD?logo=freecad&logoColor=418FDE&label=FreeCAD&color=418FDE){ style='vertical-align: middle;' }

When using the Flatpak version of [FreeCAD](https://www.freecad.org/){ external-link } your system's file manager cannot generate a thumbnail for two main reasons. One, the sandboxed Flatpak runtime does not have read / write access to the thumbnail cache directory. Two, the Flatpak version of the FreeCAD application does not ship the `freecad-thumbnailer` script required to generate the thumbnail.

We can still get thumbnail generation for `.FCStd` files by downloading the script from the FreeCAD project's [GitHub](https://github.com/FreeCAD/FreeCAD){ external-link } repository. This works because the thumbnailer script does not depend on FreeCAD. An `.FCStd` file is just a zip archive, so the script just needs to extract the PNG image from it. This tutorial will guide you step-by-step through configuring FreeCAD thumbnails in your file manager.

[Install FreeCAD&ensp;:brands-flathub:](https://flathub.org/en/apps/org.freecad.FreeCAD){ .md-button }

### :symbols-file-terminal:&ensp;Thumbnailer Script

1.  Download the `freecad-thumbnailer` script using the command below, or using your web browser from [here](https://github.com/FreeCAD/FreeCAD/blob/main/src/Tools/freecad-thumbnailer.in).

    ``` bash
    curl -fsSL https://raw.githubusercontent.com/FreeCAD/FreeCAD/refs/heads/main/src/Tools/freecad-thumbnailer.in -o freecad-thumbnailer
    ```

2.  Open the file in a text editor and replace `#!/usr/bin/python3` on the first line with `#!/usr/bin/env python3`. Also, if you downloaded the script in your web browser, rename the file to remove the `.in` file extension.
3.  Copy the file to the `/usr/local/bin` directory:

    ``` bash
    sudo mv freecad-thumbnailer /usr/local/bin
    ```

4.  Make the script executable:

    ``` bash
    sudo chmod +x /usr/local/bin/freecad-thumbnailer
    ```

### :symbols-file-cog:&ensp;Configuration File

1.  Create a `freecad.thumbnailer` file in the `/usr/share/thumbnailers` directory:

    ``` bash
    sudo nano /usr/share/thumbnailers/freecad.thumbnailer
    ```

2.  Copy and paste the following code into the `freecad.thumbnailer` file, then save and close the file.

    ``` ini { .mono-title title="/usr/share/thumbnailers/freecad.thumbnailer" }
    [Thumbnailer Entry]
    TryExec=freecad-thumbnailer
    Exec=freecad-thumbnailer -s %s %i %o
    MimeType=application/x-extension-fcstd;
    ```

    ++ctrl+o++&ensp;:symbols-move-right:&ensp;++enter++&ensp;_(to save)_

    ++ctrl+x++&ensp;_(to close)_

3.  Restart the Dolphin file manager, then go to **Configure Dolphin**&ensp;:symbols-move-right:&ensp;**Interface**&ensp;:symbols-move-right:&ensp;**Previews** and check **"FreeCAD document files"**. Now your FreeCAD files should be displayed with thumbnails in the file manager.
4.  If your FreeCAD files do not automatically display thumbnails, make sure you have the setting to save thumbnails in FreeCAD enabled. Go to **Edit**&ensp;:symbols-move-right:&ensp;**Preferences**&ensp;:symbols-move-right:&ensp;**Document** and check the box next to **"Save thumbnail into project file when saving document."** After this you will need to open your FreeCAD files and save them again to generate a thumbnail.

    <figure markdown="span">
      ![FreeCAD thumbnails in Dolphin file manager](../assets/screenshots/freecad-thumbnails-light.png#only-light){ width="400" .on-glb }
      ![FreeCAD thumbnails in Dolphin file manager](../assets/screenshots/freecad-thumbnails-dark.png#only-dark){ width="400" .on-glb }
    <figcaption>A screenshot of the KDE Plasma Dolphin file manager showing a folder of FreeCAD project files with their thumbnails replacing the regular file icon.</figcaption>
    </figure>

5.  Finally, if you still do not see thumbnails after enabling the setting in FreeCAD and re-saving the files, you may need to clear the user's thumbnail cache. You can do this with the following command:

    ``` bash
    rm -rf ~/.cache/thumbnails/*
    ```

!!! tip

    **FreeCAD Thumbnailer Setup Script**
    { #freecad-thumbnailer-setup-script }

    ![release badge](https://img.shields.io/github/v/tag/benhaube/freecad-thumbnailer-setup-script?label=Release&color=FF585E){ style='vertical-align: middle;' }

    I have written a Bash script that automates the process in this tutorial. You can download the script in my [GitHub](https://github.com/benhaube/freecad-thumbnailer-setup-script){ external-link } repository. The script will download the `freecad-thumbnailer` file from the FreeCAD repository, download the application icon for files without a thumbnail, create the `freecad.thumbnailer` configuration file, then move them into their appropriate directories. Fully automating the setup process, and cleaning up the temporary directory it creates.

    [Setup Script&ensp;:brands-github:](https://github.com/benhaube/freecad-thumbnailer-setup-script/releases/latest){ .md-button }

    **Download & Run Script**
    { #download-run-script }

    1. Download the latest version of the script from "Releases" in the web browser or with one of the commands below:

        ``` bash
        # Using the 'curl' command:
        curl -fsSLO https://github.com/benhaube/freecad-thumbnailer-setup-script/releases/latest/download/freecad-thumbnailer-setup.sh

        # Using the 'wget' command:
        wget https://github.com/benhaube/freecad-thumbnailer-setup-script/releases/latest/download/freecad-thumbnailer-setup.sh
        ```

    2. Make the script executable:

        ``` bash
        chmod +x freecad-thumbnailer-setup.sh
        ```

    3. Run the script as the superuser:

        ``` bash
        sudo ./freecad-thumbnailer-setup.sh
        ```
