---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: symbols/message-square-dot
title: Setup SSH Login Notification
subtitle: With Email SMTP and Gotify
description: Get notified whenever a new SSH session is established on your servers.
tags:
  - Infrastructure
  - Linux
  - Monitor
  - Network
  - Security
  - Server
  - Shell
hide:
  - toc
---

![Lucide message-square-dot icon](../assets/icons/message-square-dot.svg){ width=200 }

# Setup SSH Login Notification

_With Email SMTP and Gotify_

---

## :symbols-monitor-arrow-down-corner:&ensp;Install Required Packages

In order to send email notifications from a headless server we need to install the required packages. The `msmtp` package is a lightweight CLI utility for sending email using SMTP.

1.  For **Debian / Ubuntu** based systems, execute:

    ![msmtp package version](https://img.shields.io/debian/v/msmtp/stable?label=msmtp&color=A81D33){ style='vertical-align: middle;' }

    ``` bash linenums="1"
    sudo apt install msmtp
    ```

2.  For **Fedora / RHEL** based systems, execute:

    ![msmtp package version](https://img.shields.io/fedora/v/msmtp/koji?label=msmtp&color=51A2DA){ style='vertical-align: middle;' }

    ``` bash linenums="1"
    sudo dnf install msmtp
    ```

## :symbols-key-round:&ensp;Configure Your Email Credentials

Now we need to create the configuration file for `msmtp` so that it can log into your email account with the proper SMTP server information to send email on your behalf.

1.  Using the text editor of your choice _(e.g., nano)_, create a configuration file, `/etc/msmtprc`:

    ``` bash linenums="1"
    sudo nano /etc/msmtprc
    ```

2.  Paste the following into the configuration file:

    ``` bash { .mono-title title="/etc/msmtprc" linenums="1" hl_lines="11 13-14" }
    --8<-- "msmtprc"
    ```

    1. `starttls` may be required check your email provider's server settings. If it is set to `on`.

3.  Fill in the configuration file with your email address and the correct server information for your email provider.
4.  Save and close the `/etc/msmtprc` configuration file.
    - ++ctrl+o++&ensp;to save
    { .no-bullets }
    - ++ctrl+x++&ensp;to close
    { .no-bullets }
5.  Set restrictive permissions for the configuration file.

    ``` bash linenums="1"
    sudo chmod 600 /etc/msmtprc
    sudo chown root:root /etc/msmtprc
    ```

    !!! security

        This file contains sensitive server information, so it must be readable only by root.

6.  Create the hidden file containing the app password for your email login in the **root** user's home directory.

    ``` bash { .wrap-code linenums="1" }
    read -s -p "Enter your Email App Password: " EMAIL_PASS && sudo bash -c "echo $EMAIL_PASS > /root/.email_app_password" && echo
    ```

    ???+ tip

        **2FA / MFA** 

        :   If you have 2FA / MFA enabled on your email account, you will need to create a unique "App password."

    !!! security 

        The `read -s` command is used here to securely enter the password without storing it in your shell history.

7.  Set the required permissions for the `/root/.email_app_password` file. This is crucial for security, as this file contains the actual login credential.

    ``` bash linenums="1"
    sudo chmod 600 /root/.email_app_password
    sudo chown root:root /root/.email_app_password
    ```

## :symbols-message-square-warning:&ensp;Enable Login Alerts with PAM

???+ question

    **What is PAM?**

    :   **PAM** is the most effective way to fire a hook every time an SSH session opens or closes. When someone logs in with SSH, the system requests instructions from PAM. Usually, PAM checks passwords, keys, or 2FA, but we can also tell it: “Every time a new SSH session starts, run this script.”

1.  Edit `/etc/pam.d/sshd` and add the following **after** the existing "session" lines:

    ``` bash title="Edit File" linenums="1"
    sudo cp /etc/pam.d/sshd /etc/pam.d/sshd.bkp  # (1)! 
    sudo -e /etc/pam.d/sshd  # (2)!
    ```

    1. Make a backup of the `/etc/pam.d/sshd` file to restore in case you break something.
    2. Command to edit PAM config file.

    ``` bash title="Add to File" linenums="1"
    session     optional     pam_exec.so /usr/local/bin/ssh-login-notify.sh  # (1)!
    ```

    1. Add line to `/etc/pam.d/sshd` _after_ the existing "session" lines.

    !!! warning  

        It is important to use `#!bash sudo -e` instead of a direct editor command _(like `sudo nano`)_ when editing system configuration files. This ensures the file is checked for errors before it is saved, using the editor specified by your system's `$EDITOR` environment variable.

    The final file should look like this:

    ``` desktop { .mono-title title="/etc/pam.d/sshd" linenums="1" hl_lines="26" }
    --8<-- "pam-sshd"
    ```

2.  Save and close the file:
    - ++ctrl+o++&ensp;to save
    { .no-bullets }
    - ++ctrl+x++&ensp;to close
    { .no-bullets }

## :symbols-file-terminal:&ensp;Creating the Shell Script

Finally, it is time to create the shell script. The shell script is vital. It is what does all the work to send the email notification when you start an SSH session. It will use `msmtp` to log into your email provider's SMTP server using the configuration and password we provided earlier. The PAM, `pam_exec.so`, we configured for `sshd` will run this script every time a new SSH session begins.

1.  Create the shell script:

    ``` bash linenums="1"
    sudo nano /usr/local/bin/ssh-login-notify.sh
    ```

2.  Paste the following into your script file, and replace `example@example.com` with the email address to which you would like the notifications to be sent.

    ``` bash { .mono-title title="ssh-login-notify.sh" linenums="1" hl_lines="7" }
    --8<-- "ssh-login-notify.sh"
    ```

    1. Change `RECIPIENT=example@example.com` to the email address where you want to receive notifications.  

3.  Save and close the file:
    - ++ctrl+o++&ensp;to save
    { .no-bullets }
    - ++ctrl+x++&ensp;to close
    { .no-bullets }
4.  Give execute permission to the script:

    ``` bash linenums="1"
    sudo chmod +x /usr/local/bin/ssh-login-notify.sh  # (1)!
    ```

    1. The 'execute' permission is absolutely necessary to allow the system to execute the script.

## :symbols-flask-conical:&ensp;Testing the Setup

!!! party "Congrats!"

    Congratulations, we are done! You now have a working email notification set up. You will receive an email notification to the address defined in your script every time a new SSH session is successfully established on your server. Now we will test everything we have configured to make sure it is functioning properly.

1.  Start a new SSH session either on a new tab in your terminal application, or with a different host.
2.  Check your recipient email account to see if the email has been sent.
3.  If, for some reason, the email is not in your inbox, check your spam/junk folders.
4.  If the email is not in your spam/junk folders, check the logs to see what went wrong.

    ``` bash linenums="1"
    journalctl -t msmtp
    ```

## :symbols-badge-alert:&ensp;Bonus

![gotify release badge](https://img.shields.io/github/v/tag/gotify/server?sort=semver&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyBmaWxsPSIjNzJDN0VDIiB3aWR0aD0iMjQiIGhlaWdodD0iMjQiIHZlcnNpb249IjEuMSIgdmlld0JveD0iMCAwIDYuMzMgNi4zMyIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8cGF0aCBkPSJtNS4zOS44MzRjLS41NjkgMC0yLjMuMjg5LTIuNjQuMzQ2LTIuMy4zODktMi4zNi40ODItMi40My42MjMtLjA1OS4xMDEtLjExNS4xOTYuMTI4IDEuNDMuMTEuNTU5LjI4IDEuMzEuNDI5IDEuNzQuMDg5Ny4yNjIuMTczLjQyNS4zMzQuNDkuMDM5Ni4wMTU5LjA4MjkuMDI0OS4xMzMuMDI3Ny4wMDc0LjAwMDQwNC4wMTU1LjAwMDYyNi4wMjQyLjAwMDYyNi42MjEgMCA0LjMzLS45NDYgNC4zNy0uOTU2LjA2ODEtLjAxNzkuMTkyLS4wNzQxLjI1OS0uMjQ5LjA4NTktLjIyNy4wOTQ1LS44MTEuMDI1OC0xLjczLS4xMDEtMS4zNi0uMjAxLTEuNTEtLjIzMy0xLjU2LS4wOTc5LS4xNS0uMjcxLS4xNTktLjMyOC0uMTYyLS4wMTk3LS4wMDExLS4wNDE2LS4wMDE3LS4wNjU4LS4wMDE3bC0uMDA1NC0uMDAxMnptLS4xOTYuMzUzYy0uNDQ0LjU2NC0uODkzIDEuMTItMS4yMiAxLjUyLS4xMTQuMTM1LS4yMTEuMjQ4LS4yOS4zMzctLjA3OTcuMDg5OS0uMTQyLjE1Ni0uMTgyLjE5NGwtLjAwMTQuMDAxNS0uMDAyMS0uMDAwNjI2Yy0uMDQ3Ni0uMDE0NC0uMTItLjA0MTYtLjIxMy0uMDgwNGgtLjAwMDIxMmMtLjExLS4wNDY1LS4yNTQtLjEwOS0uNDI0LS4xODktLjUzNi0uMjQ5LTEuMzQtLjY0NS0yLjExLTEuMDUuMDIxMy0uMDA2LjA0NDYtLjAxMjMuMDY5Ny0uMDE4OC4wNzE3LS4wMTg2LjE5My0uMDQzNC4yOTItLjA2NTYuODI4LS4xOTcgMi42My0uNTAzIDMuNjgtLjYxNS4xNS0uMDE3LjI5My0uMDMyNi40LS4wNHptLjM0OC4yNjJjLjAxMTYuMDc0Ni4wMjMzLjE2MS4wMzUyLjI1OC4wMzU2LjI4OS4wNzA3LjY2MS4wOTUxIDEuMDMuMDI0NS4zNjguMDM4NS43MzMuMDMxNyAxLjAxLS4wMDIyLjA5MDUtLjAwNjguMTcyLS4wMTM4LjIzOS0uMDAzMi0uMDAyNS0uMDA2NS0uMDA1MS0uMDA5OS0uMDA3OC0uMDU1Ni0uMDQzOC0uMTM1LS4xMDYtLjIzLS4xOC0uMTkxLS4xNDctLjQ0Ni0uMzQ0LS43MDctLjUzOGgtLjAwMDIyNmMtLjE0OS0uMTA5LS4yODUtLjIwOS0uNDA4LS4yOTZsLS4wMDAyMTMtLjAwMDIxMi0uMDAzMy0uMDAyMy4wMDI3LS4wMDMxYy4zMDgtLjM2Ny43MTQtLjg3IDEuMjEtMS41MXptLTQuOS45MDdjLjA3MDYuMDM2Mi4xNTcuMDgwNS4yNTYuMTMxLjI3LjEzNy42MjguMzE4Ljk4OC40OTVoLjAwMDIxMmMuMjU2LjEyNS40ODIuMjM0LjY3NC4zMjVsLjAwNDMuMDAyMS0uMDAzMS4wMDM1LjAwMDQzNS0uMDAwMTkxYy0uMzUxLjM5LS43OTguOTMxLTEuMzUgMS42LS4wMjgyLS4wNzcxLS4wNTgyLS4xNzEtLjA4OTItLjI3Ny0uMDg1OC0uMjkzLS4xNzgtLjY3Ny0uMjYyLTEuMDYtLjA4MzgtLjM4NC0uMTU3LS43NzMtLjIwNC0xLjA3LS4wMDc5LS4wNTAzLS4wMTUyLS4wOTgtLjAyMTQtLjE0M3ptMy40MS45MzYuMDAyOS4wMDIxYy4zNjQuMjU0Ljg0LjYwOSAxLjI5Ljk3LS4zOTkuMS0xLjE0LjI4Mi0xLjg4LjQ1NC0uNTEyLjExOS0xLjAyLjIzMy0xLjQyLjMxMi0uMTY0LjAzMjYtLjMxLjA1OS0uNDI3LjA3NzEuNDkxLS41OTguOTg2LTEuMTggMS4zNS0xLjZsLjAwMTktLjAwMjEuMDAyNS4wMDFjLjI4LjEyMS40NS4xODEuNTUzLjE4OGguMDAwMjEyYy4wMDUzLjAwMDI4Ni4wMTAyLjAwMDQwMy4wMTUxLjAwMDQwMy4wMzQ2IDAgLjA1OTQtLjAwNzcuMDgxMS0uMDE1LjAxNDQtLjAwNDguMDQ3OC0uMDE3Ni4xMDktLjA2OTIuMDYxMi0uMDUxNy4xNTYtLjE0NC4zMS0uMzE2bC4wMDIxLS4wMDI1eiIvPgo8L3N2Zz4K&logoColor=72C7EC&label=Gotify%20Server&color=72C7EC){ style='vertical-align: middle;' }

If you have a [Gotify](../03_services/gotify.md) instance, you can use it to send instantaneous push notifications when a new SSH session is established using the same method. However, since Gotify uses a dead-simple REST API, literally anything that can execute a standard `curl` command or send an HTTP `POST` request can trigger a push notification. That means there are no extra configurations or packages required. Just a simple Bash script using the tools built into every Linux distribution.

[Gotify Server&ensp;:brands-github:](https://github.com/gotify/server){ .md-button }

1.  Open your Gotify Web-UI dashboard, create a new App named "SSH", and take note of the App token. We will paste the App token into the Bash script.
2.  Create the shell script:

    ``` bash linenums="1"
    sudo nano /usr/local/bin/gotify-ssh-alert.sh
    ```

3.  Paste the following code into your script file, and replace the variables `TOKEN` and `URL` with your actual Gotify App token and URL.

    ``` bash { .mono-title title="gotify-ssh-alert.sh" linenums="1" hl_lines="9 10" }
    --8<-- "gotify-ssh-alert.sh"
    ```

    1. Only trigger the alert when a session is opened, ignoring logouts or credential checks.
    2. Replace the `TOKEN` and `URL` variables with your actual Gotify App token and URL.
    3. Send the `POST` request to Gotify.

4.  Save and close the file:
    - ++ctrl+o++&ensp;to save
    { .no-bullets }
    - ++ctrl+x++&ensp;to close
    { .no-bullets }
5.  Set restrictive permissions, allow execution, and ensure `root` ownership of the `gotify-ssh-alert.sh` file:
    - This is an important security step because the script contains the secret token that authenticates with the Gotify server.

    ``` bash linenums="1"
    sudo chmod 700 /usr/local/bin/gotify-ssh-alert.sh
    sudo chown root:root /usr/local/bin/gotify-ssh-alert.sh
    ```

6.  Add this line to the `/etc/pam.d/sshd` file:
    - If you need help editing the configuration file... [:symbols-arrow-up:&thinsp;see the instructions above&thinsp;:symbols-arrow-up:](#enable-login-alerts-with-pam)

    ``` bash linenums="1"
    session     optional     pam_exec.so /usr/local/bin/gotify-ssh-alert.sh  # (1)!
    ```

    1. Add line to `/etc/pam.d/sshd` _after_ the existing "session" lines.

<figure markdown="span">
![Gotify SSH alert screenshot light](../assets/screenshots/gotify-ssh-alert-light.png#only-light){ .on-glb width=500 }
![Gotify SSH alert screenshot dark](../assets/screenshots/gotify-ssh-alert-dark.png#only-dark){ .on-glb width=500 }
    <figcaption><b>Example Alert:</b> Real-time SSH monitoring showing the authenticated user, target hostname, and source IP address.</figcaption>
</figure>

## :symbols-sticky-notes:&ensp;Important Notes

???+ note "Troubleshooting Note"

    If the logs don't immediately indicate a problem, double-check the file permissions on the two sensitive configuration files.

    - `/etc/msmtprc`: Must be owned by `root:root` and have permissions set to `600`.
    - `/root/.email_app_password`: Must be owned by `root:root` and have permissions set to `600`.

???+ tip

    :symbols-message-square-warning:&ensp;**Unattended Upgrades Notifications**
    : To use the `msmtp` email account configuration with `unattended-upgrades` you need to add a 'Sender' line to the config file to avoid the following error.

    !!! failure "Error"

        **Error 551 5.7.1** 
        : Not authorized to send from this header address.

    ---

    :symbols-wrench:&ensp;**The Fix**

    1. Open the configuration file in a text editor:

        ``` bash linenums="1"
        sudo nano /etc/apt/apt.conf.d/50unattended-upgrades
        ```

    2. Find _(or add)_ the `Sender` line and set it to your authorized email:

        ``` bash linenums="1"
        Unattended-Upgrade::Sender "your-authorized-email@domain.com";
        ```

    3. Save and close the config file:

        - ++ctrl+o++&ensp;to save
        { .no-bullets }
        - ++ctrl+x++&ensp;to close
        { .no-bullets }

    4. Restart the `unattended-upgrades` Systemd service:

        ``` bash linenums="1"
        sudo systemctl restart unattended-upgrades.service
        ```

    5. Test the fix:

        ``` bash linenums="1"
        sudo unattended-upgrade --dry-run --debug
        ```
