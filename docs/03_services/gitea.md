---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: services/gitea
title: Gitea
subtitle: Git with a Cup of Tea
description: Painless, self-hosted, all-in-one software development service. Including Git hosting, code review, team collaboration, package registry and CI/CD.
tags:
  - Active
  - Backup
  - Container
  - Development
  - File Share
  - Service
hide:
  - toc
---

![Gitea Logo](../assets/icons/git.svg){ width=200 }

# Gitea

_Git with a Cup of Tea_

[GitHub&ensp;:brands-github:](https://github.com/go-gitea/gitea){ .md-button .md-button--primary }&emsp;[Documentation&ensp;:symbols-files:](https://docs.gitea.com/){ .md-button .md-button--primary }

---

![Gitea homepage](../assets/screenshots/gitea-home-light.png#only-light){ width=400 align=right .on-glb }
![Gitea homepage](../assets/screenshots/gitea-home-dark.png#only-dark){ width=400 align=right .on-glb }

## :symbols-info:&ensp;Overview

Painless, self-hosted, all-in-one software development service. Including Git hosting, code review, team collaboration, package registry and CI/CD.

![status badge](https://uptime.rac3r4life.online/api/badge/73/status){ style='vertical-align: middle;' }&ensp;![uptime badge](https://uptime.rac3r4life.online/api/badge/73/uptime){ style='vertical-align: middle;' }&ensp;![release badge](https://img.shields.io/github/v/release/go-gitea/gitea?label=Release&color=%234493F8){ style='vertical-align: middle;' }

**Port(s)**

- `3080`
{ .no-bullets }
- `222`
{ .no-bullets }

**URL / Access**

-   :symbols-app-window:&ensp;Web-UI:
{ .no-bullets }
    - <https://storage-server.internal:3080>
-   :symbols-square-terminal:&ensp;SSH:
{ .no-bullets }
    - `git@storage-server.internal:222`

**Credentials**

-   [:services-authentik:&ensp;Authentik OAuth](https://auth.rac3r4life.online){ external-link }
{ .no-bullets }
-   [:brands-gitlab:&ensp;GitLab OAuth](https://gitlab.com/-/user_settings/applications){ external-link }
{ .no-bullets }
-   [:brands-github:&ensp;GitHub OAuth](https://github.com/settings/developers){ external-link }
{ .no-bullets }
-   [:services-bitwarden:&ensp;Bitwarden](https://vault.bitwarden.com "Bitwarden Web Vault"){ external-link }
{ .no-bullets }
    - Local Network&ensp;:symbols-move-right:&ensp;"Gitea (admin)"
    - Local Network&ensp;:symbols-move-right:&ensp;"Gitea (benhaube)"
    - SSH Keys&ensp;:symbols-move-right:&ensp;"Gitea"
    - SSH Keys&ensp;:symbols-move-right:&ensp;"Git Signing Key"
-   [:brands-ente-auth:&ensp;Ente Auth](https://auth.ente.com/login "Login – Ente Auth"){ external-link }
{ .no-bullets }
    - Local Network&ensp;:symbols-move-right:&ensp;"Gitea Admin"
    - Local Network&ensp;:symbols-move-right:&ensp;"Gitea User"
-   [:symbols-key-round:&ensp;Passkeys](https://en.wikipedia.org/wiki/Passkey){ external-link }
{ .no-bullets }
- 2FA / MFA
{ .no-bullets }
    - :symbols-key-fido2:&ensp;FIDO2 / WebAuthn
    - :symbols-clock-key:&ensp;TOTP

## :symbols-package-search:&ensp;Deployment Details

| Host Device                                                          | Method                                    | Container Name | Image                           | Status { data-sort-method="none" }                                                                              | Port(s)           |
| :------------------------------------------------------------------- | :---------------------------------------- | :------------- | :------------------------------ | :-------------------------------------------------------------------------------------------------------------- | :---------------- |
| [:symbols-server-nas:&nbsp;ZimaOS NAS](../02_hardware/zimaos_nas.md) | :symbols-container:&nbsp;Docker Container | `gitea`        | `docker.gitea.com/gitea:latest` | ![status badge](https://uptime.rac3r4life.online/api/badge/67/status?label=){ style='vertical-align: middle;' } | `3080`&ensp;`222` |
|                                                                      | :symbols-container:&nbsp;Docker Container | `gitea_runner` | `gitea/runner:latest`           | ![status badge](https://uptime.rac3r4life.online/api/badge/74/status?label=){ style='vertical-align: middle;' } | `-`               |

---

## :symbols-settings:&ensp;Configuration

--8<-- "managed-by-arcane.md"

### :symbols-folder-git-2:&ensp;Data Directories

| Contents            | Path                                                        |
| :------------------ | :---------------------------------------------------------- |
| Docker Compose File | `/media/nvme0n1p1/AppData/dockge/stacks/gitea/compose.yaml` |
| Gitea App Data      | `/media/nvme0n1p1/AppData/dockge/stacks/gitea/data/`        |
| Runner Data         | `/media/nvme0n1p1/AppData/dockge/stacks/gitea/runner-data`  |
| Gitea Config File   | `../data/gitea/conf/app.ini`                                |
| Runner Config File  | `../runner-data/config.yaml`                                |
| HTTP/S Cert & Key   | `../data/gitea/https/`                                      |
| Repository Data     | `../data/git/repositories/`                                 |
| SSH Data            | `../data/ssh/`                                              |

### :symbols-file-code-corner:&ensp;Docker Compose File

``` yaml { .mono-title title="../AppData/dockge/stacks/gitea/compose.yaml" }
--8<-- "gitea.yml"
```

### :symbols-file-cog:&ensp;Gitea Config File

``` ini { .mono-title title="../data/gitea/conf/app.ini" }
--8<-- "gitea_app.ini"
```

### :symbols-shield-check:&ensp;Configure HTTPS

1. Connect to the Gitea container's _(`gitea`)_ shell over SSH or via [Arcane](arcane.md).
2. Create the `/data/gitea/https` directory and generate the certificate & key files:

    ``` bash
    mkdir -p /data/gitea/https
    cd /data/gitea/https && gitea cert --host storage-server.internal
    ```

3. Set the permissions to ensure the Gitea runtime user _(`git`)_ can read the key while keeping it restricted:

    ``` bash
    chown git:git /data/gitea/https/cert.pem /data/gitea/https/key.pem
    chmod 644 /data/gitea/https/cert.pem
    chmod 600 /data/gitea/https/key.pem
    ```

4. Update the `[server]` block in the Gitea config file and restart the container:

    ``` ini { .mono-title title="../data/gitea/conf/app.ini" linenums="15" }
    --8<-- "gitea_app.ini:15:23"
    ```

### :symbols-circle-play:&ensp;Configure Runner

1. Create the configuration file, `config.yaml`, using the [example configuration](https://docs.gitea.com/runner/reference/config-example/){ external-link }, and place it in the `../runner-data/` directory.
2. Edit the configuration to allow the self-signed certificate:

    ``` yaml { .mono-title title="../runner-data/config.yaml" }
    --8<-- "gitea_runner_config.yaml:1:2"
    ```

3. Edit the configuration to disable Docker image force pull:

    ``` yaml { .mono-title title="../runner-data/config.yaml" }
    --8<-- "gitea_runner_config.yaml:4:5"
    ```

4. Edit the configuration to enable the container healthcheck:

    ``` yaml { .mono-title title="../runner-data/config.yaml" }
    --8<-- "gitea_runner_config.yaml:7:11"
    ```

5. Set the `GITEA_INSTANCE_URL` environment variable in the Docker compose file:

    ``` yaml { .mono-title title="../AppData/dockge/stacks/gitea/compose.yaml" hl_lines="4" }
    --8<-- "gitea.yml:36:36,46:49"
    ```

6. Set the `GITEA_RUNNER_REGISTRATION_TOKEN` in the `.env` file using the variable `RUNNER_TOKEN`:

    ``` properties { .mono-title title="Example: .env" }
    RUNNER_TOKEN=8w1g64GCm7JO9riZGmvLA6IvYodemXD9S6dVcQSK
    ```

7. Restart the container stack and check the logs to confirm the new runner is registered.

### :symbols-svg:&ensp;Change Site Logo

To build a custom logo and / or favicon; clone the Gitea source repository, replace `assets/logo.svg` and / or `assets/favicon.svg` and run the command `make generate-images`. The file, `assets/favicon.svg`, is used for the favicon only. This will update the output files listed below which you can then place in `./public/assets/img` on your server.

| File                                       | Use Case                                             |
| :----------------------------------------- | :--------------------------------------------------- |
| `./public/assets/img/logo.svg`             | Site icon, app icon                                  |
| `./public/assets/img/logo.png`             | Open Graph                                           |
| `./public/assets/img/avatar_default.png`   | Default avatar image                                 |
| `./public/assets/img/apple-touch-icon.png` | Used on iOS devices for bookmarks                    |
| `./public/assets/img/favicon.svg`          | Favicon icon                                         |
| `./public/assets/img/favicon.png`          | Fallback favicon for browsers that don't support SVG |

### :symbols-palette:&ensp;Gitea GitHub Theme

![release badge](https://img.shields.io/github/v/release/lutinglt/gitea-github-theme?label=Release&color=%234493F8){ style="vertical-align: middle;" }

The built-in themes are `gitea-light`, `gitea-dark`, and `gitea-auto` _(which automatically adapts to OS settings)_. The default theme can be changed via `DEFAULT_THEME` in the `[ui]` section of `app.ini`. Gitea also has support for user themes, which means every user can select which theme should be used. The list of themes a user can choose from can be configured with the `THEMES` value in the `[ui]` section of `app.ini`.

[Gitea GitHub Theme&ensp;:brands-github:](https://github.com/lutinglt/gitea-github-theme){ .md-button }

#### Install Themes

1. Download the latest `theme-github.tar.gz` file from the "Releases" page.
2. Extract the CSS files, and place them in the `./public/assets/css/` directory on the server.
3. Add `<theme-name>` of your desired themes to the comma-separated list of setting `THEMES` in `app.ini`, or leave `THEMES` empty to allow all themes.

    ``` ini { title="Example" linenums="110" }
    --8<-- "gitea_app.ini:108:110"
    ```

### :symbols-layout-template:&ensp;Gitea Mail Templates

![Gitea Release](https://img.shields.io/gitea/v/release/KenanZhu/GiteaMailTemplates?gitea_url=https%3A%2F%2Fgitea.kenanzhu.com&label=Release&color=%234493F8){ style="vertical-align: middle;" }

The `./templates/mail` folder allows changing the body of every mail of Gitea. Templates to override can be found in the `templates/mail` directory of Gitea source. Override by making a copy of the file under `./templates/mail` using a full path structure matching source.

[Gitea Mail Templates&ensp;:brands-git:](https://gitea.kenanzhu.com/KenanZhu/GiteaMailTemplates){ .md-button }

#### Installation

1. **Choose a package** &ndash; Check your Gitea version with `gitea --version`, then select a template release from the [compatibility matrix](https://gitea.kenanzhu.com/KenanZhu/GiteaMailTemplates/src/branch/main/COMPATIBILITY.md#compatibility-matrix).
2. **Copy onto server** &ndash; Copy the chosen theme's `mail/` contents into `./templates/mail/`, then restart Gitea.
3. **Confirm it works** &ndash; Trigger a notification that uses Gitea's mail templates, such as a password-reset email for a test account, and check its appearance and links. The administration test-email button does not use custom mail templates.
