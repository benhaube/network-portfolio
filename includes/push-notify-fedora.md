<!-- 
Copyright (c) 2026 Benjamin Haube
SPDX-License-Identifier: ISC
-->

### :symbols-message-square-dot:&ensp;Push Notifications

![release badge](https://img.shields.io/github/v/tag/benhaube/gotify-dunst?label=Release&color=72C7EC&link=https%3A%2F%2Fgithub.com%2Fbenhaube%2Fgotify-dunst%2Freleases%2Flatest){ style='vertical-align: middle;' }

To receive push notifications from the self-hosted [Gotify](../03_services/gotify.md) server there is a lightweight, Python powered Systemd service available that uses the [Dunst](https://dunst-project.org/){external-link} notification daemon to integrate with the KDE Plasma desktop environment. No native RPM package exists, so we need to clone the GitHub code repository an and build it from source.

[Gotify-Dunst&ensp;:brands-github:](https://github.com/benhaube/gotify-dunst){ .md-button }

#### Features

- Receive notifications via WebSocket
- Display notifications with Dunst _(notify-send)_
- Notification priority adopted from Gotify
- Automatically fetch application icons

#### Installation

1.  Install the required dependencies using the `dnf` package manager.

    ``` bash
    sudo dnf install -y git make libnotify python3-websocket-client
    ```

2.  Clone the GitHub code repository.

    ``` bash
    git clone git@github.com:benhaube/gotify-dunst.git
    cd gotify-dunst/
    ```

3.  Compile and install the service.

    ``` bash
    sudo make install
    ```

4.  Copy the configuration file, `gotify-dunst.conf`, to the configuration directory, then enter the Gotify server address and client token.

    ``` bash
    cp gotify-dunst.conf ~/.config/gotify-dunst/
    nano ~/.config/gotify-dunst/gotify-dunst.conf
    ```

    ``` cfg title="Example"
    [server]
    ssl=true
    domain=push.example.com
    token=C2Un.92TZBzsukg
    ```

5.  Enable the Systemd service.

    ``` bash
    systemctl --user enable --now gotify-dunst.service
    ```
