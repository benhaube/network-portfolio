---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: services/glances
title: Glances
subtitle: An Eye on Your System
description: Glances an Eye on your system. A 'top' / 'htop' alternative for GNU / Linux, BSD, Mac OS and Windows operating systems.  
tags:
  - Active
  - Container
  - Monitor
  - Service
hide:
  - toc
---

![Glances Logo](../assets/icons/glances-light.svg#only-light){ width=200 }
![Glances Logo](../assets/icons/glances-dark.svg#only-dark){ width=200 }

# Glances

_An Eye on Your System_

[GitHub&ensp;:brands-github:](https://github.com/nicolargo/glances){ .md-button .md-button--primary }&emsp;[Documentation&ensp;:symbols-files:](https://glances.readthedocs.io/en/latest/){ .md-button .md-button--primary }

---

![Glances on ZimaOS-NAS](../assets/screenshots/glances-zimaos-nas-light.png#only-light){ width=400 align=right .on-glb }
![Glances on ZimaOS-NAS](../assets/screenshots/glances-zimaos-nas-dark.png#only-dark){ width=400 align=right .on-glb }

## :symbols-info:&ensp;Overview

Glances an Eye on your system. A `top` / `htop` alternative for GNU / Linux, BSD, Mac OS and Windows operating systems.  

![status badge](https://uptime.rac3r4life.online/api/badge/46/status){ style='vertical-align: middle;' }&ensp;![uptime badge](https://uptime.rac3r4life.online/api/badge/46/uptime){ style='vertical-align: middle;' }&ensp;![release badge](https://img.shields.io/github/v/release/nicolargo/glances?label=Release&color=%2357cb6a){ style='vertical-align: middle;' }

**Port(s)**

- `61208`
{ .no-bullets }

**URL / Access**

-   :symbols-layers:&ensp;Debian Server
{ .no-bullets }
    - <http://debian-vm.internal:61208>
-   :symbols-server:&ensp;Pi 4B Server
{ .no-bullets }
    - <http://pi-server.internal:61208>
-   :symbols-server:&ensp;Pi Zero Server
{ .no-bullets }
    - <http://pi-zero.internal:61208>
-   :symbols-server-nas:&ensp;ZimaOS NAS
{ .no-bullets }
    - <http://storage-server.internal:61208>
    - <http://storage-server-2.internal:61208>

## :symbols-package-search:&ensp;Deployment Details

| Host Device                                                                 | Method                                    | Container Name | Image                           | Status { data-sort-method="none" }                                                                               | Port(s) |
| :-------------------------------------------------------------------------- | :---------------------------------------- | :------------- | :------------------------------ | :--------------------------------------------------------------------------------------------------------------- | :------ |
| [:symbols-layers:&nbsp;Debian Server](../02_hardware/debian_server.md)      | :symbols-tux:&nbsp;Native Linux           | `-`            | `-`                             | ![status badge](https://uptime.rac3r4life.online/api/badge/202/status?label=){ style='vertical-align: middle;' } | `61208` |
| [:symbols-server:&nbsp;Pi 4B Server](../02_hardware/pi_4b_server.md)        | :symbols-container:&nbsp;Docker Container | `glances`      | `nicolargo/glances:latest`      | ![status badge](https://uptime.rac3r4life.online/api/badge/45/status?label=){ style='vertical-align: middle;' }  | `61208` |
| [:symbols-server:&nbsp;Pi Zero Server](../02_hardware/pi_zero_2w_server.md) | :symbols-tux:&nbsp;Native Linux           | `-`            | `-`                             | ![status badge](https://uptime.rac3r4life.online/api/badge/203/status?label=){ style='vertical-align: middle;' } | `61208` |
| [:symbols-server-nas:&nbsp;ZimaOS NAS](../02_hardware/zimaos_nas.md)        | :symbols-container:&nbsp;Docker Container | `glances`      | `nicolargo/glances:latest-full` | ![status badge](https://uptime.rac3r4life.online/api/badge/44/status?label=){ style='vertical-align: middle;' }  | `61208` |

---

## :symbols-settings:&ensp;Configuration

--8<-- "managed-by-arcane.md"

### :symbols-folder-git-2:&ensp;Data Directories

#### Native Linux

| Contents              | Path                                  |
| :-------------------- | :------------------------------------ |
| Binary                | `~/.local/bin/glances`                |
| Glances Configuration | `~/.config/glances/glances.conf`      |
| Systemd Unit File     | `/etc/systemd/system/glances.service` |

#### Pi 4B Server

| Contents              | Path                               |
| :-------------------- | :--------------------------------- |
| Glances Configuration | `/opt/stacks/glances/glances.conf` |
| Docker Compose File   | `/opt/stacks/glances/compose.yaml` |

#### ZimaOS NAS

| Contents              | Path                                                          |
| :-------------------- | :------------------------------------------------------------ |
| Glances Configuration | `/media/nvme0n1p1/AppData/dockge/stacks/glances/glances.conf` |
| Docker Compose File   | `/media/nvme0n1p1/AppData/dockge/stacks/glances/compose.yaml` |

### :symbols-tux:&ensp;Native Linux

In addition to the Docker images, Glances is available on PyPI using a native Python binary. By using PyPI, you are sure to have the latest stable version. The servers, [Debian Server](../02_hardware/debian_server.md) and [Pi Zero Server](../02_hardware/pi_zero_2w_server.md), use the Python binary version instead of the Docker image to save system resources.

#### Install

1.  Install Python, `pipx`, and other dependencies:

    ``` bash
    sudo apt update && sudo apt install -y python3-full python3-dev pipx
    ```

2.  Install Glances with the `pipx` package manager:

    ``` bash
    pipx install 'glances[all]'
    ```

3.  Ensure the `~/.local/bin` directory is included in the `$PATH` by adding the following to the `~/.bashrc` file:

    ``` bash
    if [ -d "$HOME/.local/bin" ] ; then
        PATH="$HOME/.local/bin:$PATH"
    fi
    ```

4.  Reload the shell and check the path to confirm it includes `~/.local/bin`:

    ``` bash
    source ~/.bashrc && echo $PATH | tr ":" "\n"
    ```

    ``` shell-session { title="Example Output" }
    admin@pi-zero:~ $ source ~/.bashrc && echo $PATH | tr ":" "\n"
    /home/admin/.local/bin
    /usr/local/sbin
    /usr/local/bin
    /usr/sbin
    /usr/bin
    /sbin
    /bin
    ```

    ??? tip

        You can add a shortcut for the formatted `$PATH` output to your `~/.bashrc` by creating the alias, `showpath`. The formatted output is much easier to read than simply using the command, `#!bash echo $PATH`.

        ``` bash
        alias showpath='echo $PATH | tr ":" "\n"'
        ```

5.  Enable shell tab completion for the Bash shell:

    ``` bash
    glances --print-completion bash | sudo tee -a /etc/bash_completion.d/glances
    source /etc/bash_completion.d/glances
    ```

#### Configure

!!! note

    Glances reads its configuration from a single `glances.conf` file, laid over built-in defaults and overridden by environment variables. A template is available in the `/usr{,/local}/share/doc/glances` _(Unix-like)_ directory or directly on [GitHub](https://raw.githubusercontent.com/nicolargo/glances/master/conf/glances.conf){ external-link }.

    [Config Template&ensp;:symbols-download:](../assets/other/glances.conf){ .md-button }

1.  Create the Glances configuration directory within the `admin` user's `$HOME` directory:

    ``` bash
    mkdir -p ~/.config/glances
    ``` 

2.  Download the `glances.conf` template file from the GitHub repository into the `~/.config/glances` directory:

    ``` bash
    curl -fsSL https://raw.githubusercontent.com/nicolargo/glances/master/conf/glances.conf -o ~/.config/glances/glances.conf
    ```

3.  Edit the `glances.conf` configuration file in a text editor to change your desired settings:

    ``` bash
    nano ~/.config/glances/glances.conf
    ```

4.  Save and close the configuration file:
    - ++ctrl+o++&ensp;:symbols-move-right:&ensp;++enter++&ensp;_(to save)_
    { .no-bullets }
    - ++ctrl+x++&ensp;_(to exit)_
    { .no-bullets }

#### Systemd Service

1.  To start the Glances server automatically at boot, create a Systemd service unit file and paste in the following code:

    ``` bash
    sudo nano /etc/systemd/system/glances.service
    ```

    ``` systemd { .mono-title title="/etc/systemd/system/glances.service" }
    --8<-- "glances.service"
    ```

2.  Save and close the file:
    - ++ctrl+o++&ensp;:symbols-move-right:&ensp;++enter++&ensp;_(to save)_
    { .no-bullets }
    - ++ctrl+x++&ensp;_(to exit)_
    { .no-bullets }
3.  Reload the Systemd daemons:

    ``` bash
    sudo systemctl daemon-reload
    ```

4.  Enable and start `glances.service`:

    ``` bash
    sudo systemctl enable --now glances.service
    ```

5.  Check the status of the service to confirm it started with no issues:

    ``` bash
    systemctl status glances.service
    ```

    ``` shell-session { title="Example Output" }
    admin@pi-zero:~ $ systemctl status glances.service
        ● glances.service - Start Glances server at boot
        Loaded: loaded (/etc/systemd/system/glances.service; enabled; preset: enabled)
        Active: active (running) since Sun 2026-12-06 12:16:57 EST; 1h 7min ago
    Invocation: 1daee523da6b4b1bbb1f7c0c27d5a46d
      Main PID: 947 (glances)
         Tasks: 9 (limit: 218)
        Memory: 26.8M (peak: 58.6M, swap: 30.1M, swap peak: 31M)
           CPU: 2min 33.819s
        CGroup: /system.slice/glances.service
                └─947 /home/admin/.local/share/pipx/venvs/glances/bin/python /home/admin/.local/bin/glances -w

    Dec 06 12:17:22 pi-zero glances[947]: 2026-12-06 12:17:22,474 -- INFO -- Glances Web User Interface enabled at /
    Dec 06 12:17:22 pi-zero glances[947]: 2026-12-06 12:17:22,475 -- INFO -- Starting Glances 5.0.0 server on http://0.0.0.0:61208
    ```

### :symbols-file-code-corner:&ensp;Docker Compose File

#### Pi 4B Server

``` yaml { .mono-title title="/opt/stacks/glances/compose.yaml" }
--8<-- "glances-pi-4b.yml"
```

1. See all image tags here:&ensp;[Docker Hub](https://hub.docker.com/r/nicolargo/glances/tags){ external-link }
2. Please set to your local timezone _(or use local `${TZ}` environment variable if set on your host)_.

#### ZimaOS NAS

``` yaml { .mono-title title="../AppData/dockge/stacks/glances/compose.yaml" }
--8<-- "glances-zima.yml"
```
