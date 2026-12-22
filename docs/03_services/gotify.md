---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: services/gotify-notification
title: Gotify
subtitle: Push Notifications
description: A simple server for sending and receiving messages in real-time per WebSocket.
tags:
  - Active
  - Container
  - Monitor
  - Notify
  - Service
hide:
  - toc
---

![Gotify logo](../assets/icons/gotify.svg){ width=200 }

# Gotify

_Push Notifications_

[GitHub&ensp;:brands-github:](https://github.com/gotify/server){ .md-button .md-button--primary }&emsp;[Documentation&ensp;:symbols-files:](https://gotify.net/docs/){ .md-button .md-button--primary }

---

![Gotify notification homepage](../assets/screenshots/gotify-home-light.png#only-light){ width=400 align=right .on-glb }
![Gotify notification homepage](../assets/screenshots/gotify-home-dark.png#only-dark){ width=400 align=right .on-glb }

## :symbols-info:&ensp;Overview

A simple server for sending and receiving messages in real-time per WebSocket. _(Includes a sleek Web-UI)_

![status badge](https://uptime.rac3r4life.online/api/badge/85/status){ style='vertical-align: middle;' }&ensp;![uptime badge](https://uptime.rac3r4life.online/api/badge/85/uptime){ style='vertical-align: middle;' }&ensp;![cert expire badge](https://uptime.rac3r4life.online/api/badge/142/cert-exp){ style='vertical-align: middle;' }&ensp;![release badge](https://img.shields.io/github/v/release/gotify/server?label=Release&color=%2372C7EC){ style='vertical-align: middle;' }

**Port(s)**

-    `8180`
{ .no-bullets }

**URL / Access**

- <http://storage-server.internal:8180>
{ .no-bullets }
- <http://storage-server-2.internal:8180>
{ .no-bullets }
- <https://gotify.rac3r4life.online>&nbsp;&ndash;&nbsp;:symbols-webhook:&nbsp;_notification webhook_
{ .no-bullets }

**Credentials**

- [:services-authentik:&ensp;Authentik OAuth](https://auth.rac3r4life.online){ external-link }
{ .no-bullets }
- [:services-bitwarden:&ensp;Bitwarden](https://vault.bitwarden.com "Bitwarden Web Vault"){ external-link }
{ .no-bullets }
    - Local Network&ensp;:symbols-move-right:&ensp;"Gotify (admin)"
    - Local Network&ensp;:symbols-move-right:&ensp;"Gotify (bhaube)"

## :symbols-message-square-dot:&ensp;Notifications

| Application&emsp;:symbols-info:{ title="Click on the links in this column to jump to the corresponding documentation." } | Role / Notes { data-sort-method="none" }                                |
| :----------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------- |
| [:services-arcane:&nbsp;Arcane](#arcane)                                                                                 | Receive push notifications from the Arcane service.                     |
| [:symbols-router:&nbsp;Asus Router](#asus-router)                                                                        | Receive push notifications from the **ASUS RT-BE92U** wireless router.  |
| [:services-beszel:&nbsp;Beszel](#beszel)                                                                                 | Receive push notifications from the Beszel service about server health. |
| [:brands-debian:&nbsp;Debian Server](../02_hardware/debian_server.md#docker-cleanup)                                     | Receive push notifications from the Debian 13 VM server.                |
| [:brands-fedora:&nbsp;Fedora Linux PCs](#fedora-linux-pcs)                                                               | Receive push notifications when the `home-bkp-nas.sh` script runs.      |
| [:services-healthchecks:&nbsp;Healthchecks](healthchecks.md#gotify)                                                      | Receive push notifications from the Healthchecks service.               |
| [:services-homebox:&nbsp;Homebox Alerts](#homebox)                                                                       | Receive push notifications from the Homebox service.                    |
| [:brands-raspberry-pi:&nbsp;Pi 4B Server](../02_hardware/pi_4b_server.md#docker-cleanup)                                 | Receive push notifications from the Raspberry Pi 4B server.             |
| [:brands-raspberry-pi:&nbsp;Pi Zero Server](../02_hardware/pi_zero_2w_server.md#docker-cleanup)                          | Receive push notifications from the Raspberry Pi Zero server.           |
| [:symbols-square-terminal:&nbsp;SSH Alerts](#ssh-alerts)                                                                 | Receive push notifications for new SSH sessions.                        |
| [:services-uptime-kuma:&nbsp;Uptime Kuma](#uptime-kuma)                                                                  | Receive push notifications from Uptime Kuma.                            |
| [:services-zimaos:&nbsp;ZimaOS NAS](#zimaos-nas)                                                                         | Receive push notifications from the ZimaOS NAS.                         |

## :symbols-package-search:&ensp;Deployment Details

| Host Device                                                          | Method                                    | Container Name | Image                  | Status { data-sort-method="none" }                                                                              | Port(s) |
| :------------------------------------------------------------------- | :---------------------------------------- | :------------- | :--------------------- | :-------------------------------------------------------------------------------------------------------------- | :------ |
| [:symbols-server-nas:&nbsp;ZimaOS NAS](../02_hardware/zimaos_nas.md) | :symbols-container:&nbsp;Docker Container | `gotify`       | `gotify/server:latest` | ![status badge](https://uptime.rac3r4life.online/api/badge/85/status?label=){ style='vertical-align: middle;' } | `8180`  |

---

## :symbols-settings:&ensp;Configuration

--8<-- "managed-by-arcane.md"

### :symbols-folder-git-2:&ensp;Data Directories

| Contents            | Path                                                           |
| :------------------ | :------------------------------------------------------------- |
| Docker Compose File | `/media/nvme0n1p1/AppData/dockge/stacks/gotify/compose.yaml`   |
| Gotify Database     | `/media/nvme0n1p1/AppData/dockge/stacks/gotify/data/gofify.db` |
| Application Icons   | `/media/nvme0n1p1/AppData/dockge/stacks/gotify/data/images`    |
| Gotify Plugins      | `/media/nvme0n1p1/AppData/dockge/stacks/gotify/data/plugins`   |

### :symbols-file-code-corner:&ensp;Docker Compose File

``` yaml { .mono-title title="../AppData/dockge/stacks/gotify/compose.yaml" linenums="1" }
--8<-- "gotify.yml"
```

1. Sets your initial `admin` password. Change the `admin` password after first login.
2. Place the **"Client ID"** and **"Client Secret"** in the `.env` file with the variables `CLIENT_ID` and `CLIENT_SECRET`.

### :brands-fedora:&ensp;Fedora Linux PCs

1.  Enter the Gotify webhook URL and application token in the variables at the top of the script, `home-bkp-nas.sh`.

    ``` bash { .mono-title title="~/.local/bin/home-bkp-nas.sh" linenums="3" hl_lines="10 11" }
    --8<-- "home-bkp-nas.sh:3:13"
    ```

    1. `DEST_DIR` is set automatically using the variable, `HOSTNAME`.
    2. Replace the `GOTIFY_TOKEN` and `GOTIFY_URL` variables with your actual Gotify App token and URL.

2.  Ensure the Gotify notification code is included at the bottom of the script, `home-bkp-nas.sh`.

    ``` bash { .mono-title title="~/.local/bin/home-bkp-nas.sh" linenums="59" }
    --8<-- "home-bkp-nas.sh:61"
    ```

3.  That is all the extra configuration needed. Now, every time the backup script runs a notification will be sent to the Gotify server showing the success or failure of the backup.

### :services-beszel:&ensp;Beszel

1.  Open the [Beszel Hub](https://beszel.rac3r4life.online){ external-link } settings menu, go to the **"Notifications"** sub-menu, and enter the following URL into the **"Webhook / Push Notifications"** section.

    ``` text linenums="1"
    gotify://gotify.rac3r4life.online/<YourAppToken>
    ```

2.  Click the **"Test URL"** button to send a test notification and verify functionality.

### :services-homebox:&ensp;Homebox

![Homebox notification settings screenshot](../assets/screenshots/homebox-notify-light.png#only-light){ .on-glb width=325 align=right }
![Homebox notification settings screenshot](../assets/screenshots/homebox-notify-dark.png#only-dark){ .on-glb width=325 align=right }

1.  Log into the [Homebox](https://homebox.rac3r4life.online){ external-link } Web application.
2.  Click the arrow to expand the "Collections" menu on the left side-bar, then click "Notifiers."
3.  Click the "Create" button.
4.  Fill out the name and URL fields.

    **URL Format:**

    ``` text linenums="1"
    gotify://gotify.rac3r4life.online/<YourAppToken>
    ```

5.  Click the "Test" button to send a test notification.
6.  Click "Submit" to save the new notification.

### :symbols-router:&ensp;Asus Router

#### WAN IP Change

!!! note inline end

    The `ddns-start` script also contains the code to update the [DDNS](ddns.md) service.

1.  Create the custom script:

    ``` sh linenums="1"
    nano /jffs/scripts/ddns-start
    ```

2.  Paste this code into the file, then save and close.

    ``` sh { .mono-title title="/jffs/scripts/ddns-start" linenums="1" hl_lines="5 13 14" }
    --8<-- "ddns-start.sh"
    ```

    1.  Replace the `TOKEN` and `URL` variables with your actual Gotify App token and URL.
    2.  `$1` is the new IP passed by the router.
    3.  Replace the `KEY` variable with the key provided by addr.tools for your domain name. The Key is stored in the Bitwarden vault.

        [:services-bitwarden:&ensp;Bitwarden](https://vault.bitwarden.com "Bitwarden Web Vault"){ external-link }

        - Local Network&ensp;:symbols-move-right:&ensp;"DDNS Key (myaddr.tools)"

3.  Make the script executable:

    ``` sh linenums="1"
    chmod +x /jffs/scripts/ddns-start
    ```

#### BACKUPMON Alerts

1.  Create the custom wrapper script:

    ``` sh linenums="1"
    nano /jffs/scripts/gotify-backupmon.sh
    ```

2.  Paste this code into the file, then save and close.

    ``` sh { .mono-title title="/jffs/scripts/gotify-backupmon.sh" linenums="1" hl_lines="4 5" }
    --8<-- "gotify-backupmon.sh"
    ```

    1. Replace the `TOKEN` and `URL` variables with your actual Gotify App token and URL.
    2. Execute `backupmon` silently.
    3. Check the exit status of the backup script, and send the appropriate notification.

3.  Make the script executable:

    ``` sh linenums="1"
    chmod +x /jffs/scripts/gotify-backupmon.sh
    ```

4.  Edit the `services-start` script to add the custom wrapper script to the `crontab` after every reboot.

    + Open the script in the `nano` text editor:

        ``` sh linenums="1"
        nano /jffs/scripts/services-start
        ```

    + Append the following code to the bottom of the script:

        ``` sh { .mono-title title="/jffs/scripts/services-start" linenums="1" }
        # (1)!
        (
            sleep 15
            cru a RunBackupMonGotify "30 2 * * 0 sh /jffs/scripts/gotify-backupmon.sh"
        ) &
        ```

        1. Append your custom cron job safely in the background.

        !!! tip

            Make sure the option, **"Schedule Backups"**, is disabled in the BACKUPMON settings to avoid conflicting / duplicate cron jobs in the `crontab`. With this setting enabled, the `crontab` will contain a line to run the BACKUPMON script on its own _(outside the Gotify wrapper script)_.

5.  Verify the `services-start` script is working, and adding the custom cron job properly.

    !!! note inline end

        You should see your job ID and schedule listed in the output. Now, when the router reboots, it will automatically rerun `services-start` and handle the manual entry for you.

    + Run the `services-start` script manually:

        ``` sh linenums="1"
        /jffs/scripts/services-start
        ```

    + Verify your cron job was successfully added to the `crontab`:

        ``` sh linenums="1"
        cru l
        ```

#### Connmon Alerts

1.  Create the script:

    ``` sh linenums="1"
    nano /opt/share/connmon.d/userscripts.d/gotify-connmon.sh
    ```

2.  Paste this code into the file, then save and close.

    ``` sh { .mono-title title="/opt/share/connmon.d/userscripts.d/gotify-connmon.sh" linenums="1" hl_lines="4 5" }
    --8<-- "gotify-connmon.sh"
    ```

    1. Replace the `TOKEN` and `URL` variables with your actual Gotify App token and URL.
    2. Default title and priority.
    3. Catch-all for any undefined triggers.
    4. Send the `POST` request to Gotify.

3.  Make the script executable:

    ``` sh linenums="1"
    chmod +x /opt/share/connmon.d/userscripts.d/gotify-connmon.sh
    ```

4.  Once saved and executable, `connmon` will automatically detect the script in the directory. You will just need to enter the `connmon` notifications menu and enable the custom user scripts option. The next time a ping threshold is breached or the connection drops entirely, connmon will fire this script, format the variables into a clean string, and push it directly to the Gotify server.

#### DHCP Event Alerts

1.  Verify the default script `dnsmasq` is currently using for its DHCP script:

    ``` sh linenums="1"
    cat /etc/dnsmasq.conf | grep dhcp-script
    ```

    !!! note

        It should return `dhcp-script=/sbin/dhcpc_lease`. If you are running add-ons that have already modified this, note the script path being used.

2.  Create a `dnsmasq.postconf` script to modify the `dnsmasq` configuration dynamically before the service starts:

    ``` sh { .mono-title title="/jffs/scripts/dnsmasq.postconf" linenums="1" }
    --8<-- "dnsmasq.postconf"
    ```

    1. Replaces the default Asuswrt-Merlin script with the custom wrapper script

3.  Create the custom wrapper script:

    : This script will act as the middleman. Dnsmasq passes four arguments to this script automatically: Action _(`add`, `old`, or `del`)_, MAC address, IP address, and Hostname.

    ``` sh { .mono-title title="/jffs/scripts/dhcp-event.sh" linenums="1" hl_lines="14 15" }
    --8<-- "dhcp-event.sh"
    ```

    1. ALWAYS execute the default Asuswrt-Merlin script first.
    2. Extract the arguments passed by dnsmasq.
    3. Only trigger the Gotify notification on new lease additions.
    4. Assign a placeholder if the device doesn't broadcast a hostname.
    5. Fire the payload via curl using Markdown formatting.

4.  Apply permissions and restart `dnsmasq` service:

    ``` sh linenums="1"
    chmod +x /jffs/scripts/dnsmasq.postconf
    chmod +x /jffs/scripts/dhcp-event.sh
    service restart_dnsmasq
    ```

    !!! tip

        To test it, simply disconnect a device from the network, manually delete its lease from the Asuswrt-Merlin UI _(or wait for it to expire)_, and reconnect it to force an `add` event.

### :symbols-square-terminal:&ensp;SSH Alerts

1.  Create the script:

    ``` bash { .mono-title title="Debian Servers:  /usr/local/bin/" linenums="1" }
    sudo nano /usr/local/bin/gotify-ssh-alert.sh
    ```

    ``` bash { .mono-title title="ZimaOS NAS:  /opt/bin/" linenums="1" }
    sudo nano /opt/bin/gotify-ssh-alert.sh  # (1)!
    ```

    1. Since **ZimaOS** is an immutable operating system, it is necessary to use the `/opt/bin/` directory. This ensures the script is not deleted after OS upgrades and / or system reboots.

    ``` sh { .mono-title title="ASUS Router:  /jffs/scripts/" linenums="1" }
    nano /jffs/scripts/gotify-ssh-alert.sh  # (1)!
    ```

    1.  **Asuswrt-Merlin** uses an embedded Linux environment _(BusyBox)_ and relies on a lightweight SSH server called **Dropbear** instead of **OpenSSH**. Because of this, it does not use Pluggable Authentication Modules (PAM) at all.

        Furthermore, the base filesystem on the router is read-only or wiped on reboot, so any changes made outside of the designated `/jffs/` partition are lost when the router restarts.

        **Asuswrt-Merlin** has a built-in feature for custom scripting via the `JFFS` partition. Instead of a PAM trigger, we can use the router's profile configuration to fire the script off whenever an interactive shell session is spawned.

2.  Paste the following code into the `nano` text editor:

    ``` bash title="Linux Servers" linenums="1" hl_lines="9 10"
    --8<-- "gotify-ssh-alert.sh"
    ```

    1. Only trigger the alert when a session is opened, ignoring logouts or credential checks.
    2. Replace the `TOKEN` and `URL` variables with your actual Gotify App token and URL.
    3. Send the `POST` request to Gotify.

    ``` sh title="ASUS Router" linenums="1" hl_lines="8 9"
    --8<-- "gotify-ssh-alert-router.sh"
    ```

    1. Only proceed if the session was initiated via SSH.
    2. Extract the client IP from the `SSH_CONNECTION` variable.
    3. Replace the `TOKEN` and `URL` variables with your actual Gotify App token and URL.
    4. Send the `POST` request to Gotify.

3.  Set restrictive permissions, allow execution, and ensure `root` ownership of the `gotify-ssh-alert.sh` file:

    ``` bash title="Debian Servers" linenums="1"
    sudo chmod 700 /usr/local/bin/gotify-ssh-alert.sh
    sudo chown root:root /usr/local/bin/gotify-ssh-alert.sh
    ```

    ``` bash title="ZimaOS NAS" linenums="1"
    sudo chmod 700 /opt/bin/gotify-ssh-alert.sh
    sudo chown root:root /opt/bin/gotify-ssh-alert.sh
    ```

    ``` sh title="ASUS Router" linenums="1"
    chmod +x /jffs/scripts/gotify-ssh-alert.sh  # (1)!
    ```

    1. Setting `root` ownership is not necessary for the ASUS router because the only available SSH user with the **Asuswrt-Merlin** firmware is the `root` user.

4.  Edit the respective configuration files:

    ``` bash { .mono-title title="Debian Servers:  /etc/pam.d/sshd" linenums="1" }
    session     optional     pam_exec.so     /usr/local/bin/gotify-ssh-alert.sh  # (1)!
    ```

    1. Add line to `/etc/pam.d/sshd` after the existing "session" lines.

    ``` bash { .mono-title title="ZimaOS NAS:  /etc/pam.d/sshd" linenums="1" }
    session     optional     /lib/security/pam_exec.so     /opt/bin/gotify-ssh-alert.sh  # (1)!
    ```

    1. Add line to `/etc/pam.d/sshd` after the existing "session" lines.  

    ``` sh { .mono-title title="ASUS Router:  /jffs/configs/profile.add" linenums="1" }
    /jffs/scripts/gotify-ssh-alert.sh &  # (1)!
    ```

    1.  Add this single line to the bottom of the file.

        **Note:** The `&` symbol at the end is crucial. It runs the script in the background so it doesn't hang or delay your SSH login prompt while it waits for the `curl` command to reach the Gotify server.

### :services-uptime-kuma:&ensp;Uptime Kuma

![Uptime Kuma "Add Notification" Settings](../assets/screenshots/gotify-uptime-kuma-light.png#only-light){ .on-glb width=325 align=right }
![Uptime Kuma "Add Notification" Settings](../assets/screenshots/gotify-uptime-kuma-dark.png#only-dark){ .on-glb width=325 align=right }

1.  Open the [Uptime Kuma](https://uptime.rac3r4life.online){ external-link } settings menu, and enter the **"Notifications"** sub-menu.
2.  Click the **"Set Up Notification"** button.
3.  In the **"Notification Type"** drop-down menu, select the option **"Gotify"**.
4.  Give your new notification a name in the **"Friendly Name"** field.
5.  Enter your unique app token in the **"Application Token"** field.
6.  Enter your Gotify server address in the **"Server URL"** field.

    ``` text linenums="1"
    https://gotify.rac3r4life.online
    ```

7.  Set your desired notification priority in the **"Priority"** field.
8.  Click the **"Test"** button before saving to confirm your settings are functional.
9.  _Optional:_
    - Toggle **"Default enabled"** if you want your notification to be enabled for all new monitors.
    - Toggle **"Apply on all existing monitors"** to apply your new notification to your existing monitors.

### :services-zimaos:&ensp;ZimaOS NAS

The ZimaOS module, [Zima Cron](http://storage-server.internal/modules/cron/index.html){ external-link }, is required to create custom cron jobs on ZimaOS. Make sure the Zima Cron module is installed with the native ZimaOS package manager, `zpkg`. Zima Cron should be installed by default on ZimaOS v1.6.0 and higher, but you can also download the Zima Cron package from the official GitHub repository, and see detailed installation instructions in the README.

[Zima Cron&ensp;:brands-github:](https://github.com/chicohaager/cron){ .md-button }

#### AppData Backup

1.  Create the custom script in the `/opt/scripts` directory:

    ``` bash linenums="1"
    sudo nano /opt/scripts/b2-appdata-bkp.sh
    ```

2.  Paste the following code into the file:

    ``` bash { .mono-title title="/opt/scripts/b2-appdata-bkp.sh" linenums="1" hl_lines="9 10" }
    --8<-- "b2-appdata-bkp.sh"
    ```

    1.  Replace the `GOTIFY_TOKEN` and `GOTIFY_URL` variables with your actual Gotify App token and URL.

    2.  The `rclone sync` command deletes files on the destination if they are removed from the source.

        Rely on B2's native "Lifecycle Rules" to keep old versions for a set number of days.

    3.  Grabs the last instance of transfer stats and cleans up the prefix.
    4.  Using `$'\n\n'` to pass line breaks into the Gotify message payload.

3.  Set the execute permission:

    ``` bash linenums="1"
    sudo chmod +x /opt/scripts/b2-appdata-bkp.sh
    ```

4.  See the [Backblaze B2 Cloud Backup](../02_hardware/zimaos_nas.md#automate-with-systemd) documentation for Systemd configuration to automate script execution.

#### Immich Backup

1.  Create the custom script in the `/opt/scripts` directory:

    ``` bash linenums="1"
    sudo nano /opt/scripts/b2-immich-bkp.sh
    ```

2.  Paste the following code into the file:

    ``` bash { .mono-title title="/opt/scripts/b2-immich-bkp.sh" linenums="1" hl_lines="9 10" }
    --8<-- "b2-immich-bkp.sh"
    ```

    1.  Replace the `GOTIFY_TOKEN` and `GOTIFY_URL` variables with your actual Gotify App token and URL.

    2.  The `rclone sync` command deletes files on the destination if they are removed from the source.

        Rely on B2's native "Lifecycle Rules" to keep old versions for a set number of days.

    3.  Grabs the last instance of transfer stats and cleans up the prefix.
    4.  Using `$'\n\n'` to pass line breaks into the Gotify message payload.

3.  Set the execute permission:

    ``` bash linenums="1"
    sudo chmod +x /opt/scripts/b2-immich-bkp.sh
    ```

4.  See the [Backblaze B2 Cloud Backup](../02_hardware/zimaos_nas.md#automate-with-systemd) documentation for Systemd configuration to automate script execution.

#### Network Devices Backup

1.  Create the custom script in the `/opt/scripts` directory:

    ``` bash linenums="1"
    sudo nano /opt/scripts/b2-backup-bkp.sh
    ```

2.  Paste the following code into the file:

    ``` bash { .mono-title title="/opt/scripts/b2-backup-bkp.sh" linenums="1" hl_lines="9 10" }
    --8<-- "b2-backup-bkp.sh"
    ```

    1.  Replace the `GOTIFY_TOKEN` and `GOTIFY_URL` variables with your actual Gotify App token and URL.

    2.  The `rclone sync` command deletes files on the destination if they are removed from the source.

        Rely on B2's native "Lifecycle Rules" to keep old versions for a set number of days.

    3.  Grabs the last instance of transfer stats and cleans up the prefix.
    4.  Using `$'\n\n'` to pass line breaks into the Gotify message payload.

3.  Set the execute permission:

    ``` bash linenums="1"
    sudo chmod +x /opt/scripts/b2-backup-bkp.sh
    ```

4.  See the [Backblaze B2 Cloud Backup](../02_hardware/zimaos_nas.md#automate-with-systemd) documentation for Systemd configuration to automate script execution.

#### Docker Cleanup

1.  Create the custom script in the `/opt/scripts` directory:

    ``` bash linenums="1"
    sudo nano /opt/scripts/docker-cleanup.sh
    ```

2.  Paste the following code into the file:

    ``` bash { .mono-title title="/opt/scripts/docker-cleanup.sh" linenums="1" hl_lines="3 4" }
    --8<-- "docker-cleanup_zima.sh"
    ```

3.  Set the execute permission:

    ``` bash linenums="1"
    sudo chmod +x /opt/scripts/docker-cleanup.sh
    ```

4.  See the [System Cleanup](../02_hardware/zimaos_nas.md#system-cleanup) documentation for Systemd configuration to automate script execution.

#### Temp Files Cleanup

1.  Create the custom script in the `/opt/scripts` directory:

    ``` bash linenums="1"
    sudo nano /opt/scripts/tmp-cleanup.sh
    ```

2.  Paste the following code into the file:

    ``` bash { .mono-title title="/opt/scripts/tmp-cleanup.sh" linenums="1" hl_lines="4 5" }
    --8<-- "code/bash/tmp-cleanup_zima.sh"
    ```

    1. Replace the `TOKEN` and `URL` variables with your actual Gotify App token and URL.

3.  Set the execute permission:

    ``` bash linenums="1"
    sudo chmod +x /opt/scripts/tmp-cleanup.sh
    ```

4.  See the [System Cleanup](../02_hardware/zimaos_nas.md#system-cleanup) documentation for Systemd configuration to automate script execution.

### :services-arcane:&ensp;Arcane

![Arcane's notification settings for Gotify](../assets/screenshots/arcane-gotify-light.png#only-light){ .on-glb width=400 align=right }
![Arcane's notification settings for Gotify](../assets/screenshots/arcane-gotify-dark.png#only-dark){ .on-glb width=400 align=right }

1. Log into the [Arcane web-UI](http://storage-server.internal:3552){ external-link }.
2. In the sidebar, navigate to:&nbsp;**Administration**&ensp;:symbols-move-right:&ensp;**Settings**&ensp;:symbols-move-right:&ensp;**Notifications**.
3. Along the top row, click the button labeled **Gotify** and enable it.
4. Enter the Gotify server's hostname and application token, then test the configuration and save the settings. _(do not include `https://`)_

    ``` text
    gotify.rac3r4life.online
    ``` 

5. **Optional:**&nbsp;Select the events you want to trigger a push notification. All events are enabled by default.

    | Event                 | Action                                                                                                          |
    | :-------------------- | :-------------------------------------------------------------------------------------------------------------- |
    | Image Update Detected | Notify when a new image version is available.                                                                   |
    | Container Updated     | Notify when a container is actually updated/restarted.                                                          |
    | System Prune Report   | Receive a summary report when a scheduled prune operation completes.                                            |
    | Vulnerability Found   | Notify when a scan finds a vulnerability that has a fixed version. _(CVE link, severity, image, fixed version)_ |
    | Auto Heal Restart     | Notify when an unhealthy container is automatically restarted.                                                  |
