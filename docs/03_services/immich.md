---
# Copyright (c) 2026 Benjamin Haube
# SPDX-License-Identifier: ISC

icon: services/immich
title: Immich
subtitle: Bye Bye, Google Photos
description: High performance self-hosted photo and video management solution.
tags:
  - Active
  - Backup
  - Container
  - File Share
  - Service
hide:
  - toc
---

![Immich Logo](../assets/icons/immich-light.svg#only-light){ width=200 }
![Immich Logo](../assets/icons/immich-dark.svg#only-dark){ width=200 }

# Immich

_Bye Bye, Google Photos_

[GitHub&ensp;:brands-github:](https://github.com/immich-app/immich){ .md-button .md-button--primary }&emsp;[Documentation&ensp;:symbols-files:](https://docs.immich.app/overview/quick-start/){ .md-button .md-button--primary }

---

![Immich library homepage](../assets/screenshots/immich-library-light.png#only-light){ width=400 align=right .on-glb }
![Immich library homepage](../assets/screenshots/immich-library-dark.png#only-dark){ width=400 align=right .on-glb }

## :symbols-info:&ensp;Overview

High performance self-hosted photo and video management solution. An alternative to closed-source, cloud-based solutions like Google Photos and iCloud Photos.

![status badge](https://uptime.rac3r4life.online/api/badge/75/status){ style='vertical-align: middle;' }&ensp;![uptime badge](https://uptime.rac3r4life.online/api/badge/75/uptime){ style='vertical-align: middle;' }&ensp;![cert expire badge](https://uptime.rac3r4life.online/api/badge/144/cert-exp){ style='vertical-align: middle;' }&ensp;![release badge](https://img.shields.io/github/v/release/immich-app/immich?label=Release&color=%234452AD#only-light){ style='vertical-align: middle;' }![release badge](https://img.shields.io/github/v/release/immich-app/immich?label=Release&color=%23AAC9FA#only-dark){ style='vertical-align: middle;' }

**Port(s)**

- `2283`
{ .no-bullets }

**URL / Access**

- <http://storage-server.internal:2283>
{ .no-bullets }
- <http://storage-server-2.internal:2283>
{ .no-bullets }
- <https://immich.rac3r4life.online>
{ .no-bullets }

**Credentials**

-   [:services-authentik:&ensp;Authentik OAuth](https://auth.rac3r4life.online){ external-link }
{ .no-bullets }
-   [:services-bitwarden:&ensp;Bitwarden](https://vault.bitwarden.com "Bitwarden Web Vault"){ external-link }
{ .no-bullets }
    - Local Network&ensp;:symbols-move-right:&ensp;"Immich (admin)"
    - Local Network&ensp;:symbols-move-right:&ensp;"Immich (bhaube)"
-   [:symbols-key-round:&ensp;Passkey](https://en.wikipedia.org/wiki/Passkey){ external-link }
{ .no-bullets }

## :symbols-package-search:&ensp;Deployment Details

| Host Device                                                          | Method                                    | Container Name            | Image                                                    | Status { data-sort-method="none" }                                                                              | Port(s) |
| :------------------------------------------------------------------- | :---------------------------------------- | :------------------------ | :------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------- | :------ |
| [:symbols-server-nas:&nbsp;ZimaOS NAS](../02_hardware/zimaos_nas.md) | :symbols-container:&nbsp;Docker Container | `immich-server`           | `ghcr.io/immich-app/immich-server:v4-release`            | ![status badge](https://uptime.rac3r4life.online/api/badge/42/status?label=){ style='vertical-align: middle;' } | `2283`  |
| -                                                                    | :symbols-container:&nbsp;Docker Container | `immich-machine-learning` | `ghcr.io/immich-app/immich-machine-learning:v4-openvino` | ![status badge](https://uptime.rac3r4life.online/api/badge/76/status?label=){ style='vertical-align: middle;' } | `-`     |
| -                                                                    | :symbols-container:&nbsp;Docker Container | `redis`                   | `docker.io/valkey/valkey:9`                              | ![status badge](https://uptime.rac3r4life.online/api/badge/77/status?label=){ style='vertical-align: middle;' } | `-`     |
| -                                                                    | :symbols-container:&nbsp;Docker Container | `database`                | `ghcr.io/immich-app/postgres:19-vectorchord1.5.0`        | ![status badge](https://uptime.rac3r4life.online/api/badge/78/status?label=){ style='vertical-align: middle;' } | `-`     |

---

## :symbols-settings:&ensp;Configuration

--8<-- "managed-by-arcane.md"

### :symbols-folder-git-2:&ensp;Data Directories

#### Docker Deploy

| Contents              | Path                                                                    |
| :-------------------- | :---------------------------------------------------------------------- |
| Docker Compose File   | `/media/nvme0n1p1/AppData/dockge/stacks/immich/compose.yaml`            |
| Environment Variables | `/media/nvme0n1p1/AppData/dockge/stacks/immich/.env`                    |
| HW Transcode          | `/media/nvme0n1p1/AppData/dockge/stacks/immich/hwaccel.transcoding.yml` |
| Machine Learning      | `/media/nvme0n1p1/AppData/dockge/stacks/immich/hwaccel.ml.yml`          |

#### Immich Application

| Contents          | Path                                          |
| :---------------- | :-------------------------------------------- |
| Postgres Database | `/media/nvme0n1p1/AppData/immich/pgdata`      |
| ML Model Cache    | `/media/nvme0n1p1/AppData/immich/model-cache` |
| Immich Redis      | `/media/nvme0n1p1/AppData/immich/redis`       |
| Immich Server     | `/media/Quick-Storage/Gallery/immich`         |
| Photo Library     | `/media/Quick-Storage/Gallery/immich/library` |

### :symbols-file-code-corner:&ensp;Docker Compose File

``` yaml { .mono-title title="../AppData/dockge/stacks/immich/compose.yaml" linenums="1" }
--8<-- "immich.yml"
```

1.  WARNING: To install Immich, follow our [guide](https://docs.immich.app/install/docker-compose){ external-link }.

    Make sure to use the [`docker-compose.yml`](https://github.com/immich-app/immich/releases/latest/download/docker-compose.yml){ external-link } of the current release. The compose file on main may not be compatible with the latest release.

2.  Set to one of `nvenc`, `quicksync`, `rkmpp`, `vaapi`, `vaapi-wsl` for accelerated transcoding.
3.  Do not edit the next line. If you want to change the media storage location on your system, edit the value of `UPLOAD_LOCATION` in the `.env` file.
4.  For hardware acceleration, add one of `-armnn`, `-cuda`, `-rocm`, `-openvino`, `-rknn` to the image tag.

    Example tag: `${IMMICH_VERSION:-release}-cuda`

5.  Uncomment the `DB_STORAGE_TYPE: 'HDD'` variable if your database isn't stored on SSDs.
6.  Do not edit the next line. If you want to change the database storage location on your system, edit the value of `DB_DATA_LOCATION` in the `.env` file.

### :symbols-file-type-corner:&ensp;Environment Variables

``` properties { .mono-title title="../AppData/dockge/stacks/immich/.env" }
--8<-- "immich.env"
```

1. You can find documentation for all the supported env variables at <https://docs.immich.app/install/environment-variables>.
2. Connection secret for postgres. You should change it to a random password. Please use only the characters, `A-Za-z0-9`, without special characters or spaces.
3. The values below this line do not need to be changed.

### :symbols-gpu:&ensp;Hardware Acceleration

This feature allows you to use a GPU to accelerate transcoding and machine learning tasks, such as Smart Search and Facial Recognition, to reduce CPU load. Note that hardware transcoding produces significantly larger videos than software transcoding with similar settings, typically with lower quality. Using slow presets and preferring more efficient codecs can narrow this gap. As this is a new feature, it is still experimental and may not work on all systems.

[Transcoding&ensp;:symbols-circle-fading-play:](https://docs.immich.app/features/hardware-transcoding/){ .md-button }&emsp;[Machine Learning&ensp;:symbols-cpu-ai:](https://docs.immich.app/features/ml-hardware-acceleration){ .md-button }

#### Transcoding

``` yaml { .mono-title title="../AppData/dockge/stacks/immich/hwaccel.transcoding.yml" }
--8<-- "immich.hwaccel.transcoding.yml"
```

1.  Configurations for hardware-accelerated transcoding.

    If using Unraid or another platform that doesn't allow multiple Compose files, you can inline the config for a backend by copying its contents into the `immich-microservices` service in the `docker-compose.yml` file.

    See <https://docs.immich.app/features/hardware-transcoding> for more info on using hardware transcoding.

2.  Enables full access to `/sys` and `/proc`, still far better than `privileged: true`.
3.  Only required to enable OpenCL-accelerated HDR :symbols-move-right: SDR tonemapping.
4.  Only required to enable OpenCL-accelerated HDR :symbols-move-right: SDR tonemapping.
5.  Only required to enable OpenCL-accelerated HDR :symbols-move-right: SDR tonemapping.
6.  Use this for `VAAPI` if you're running Immich in WSL2.

#### Machine Learning

``` yaml { .mono-title title="../AppData/dockge/stacks/immich/hwaccel.ml.yml" }
--8<-- "immich.hwaccel.ml.yml"
```

1.  Configurations for hardware-accelerated machine learning.

    If using Unraid or another platform that doesn't allow multiple Compose files, you can inline the config for a backend by copying its contents into the `immich-machine-learning` service in the `docker-compose.yml` file.

    See <https://docs.immich.app/features/ml-hardware-acceleration> for info on usage.

2.  Mali firmware for your chipset _(not always required depending on the driver)_.
3.  Mali driver for your chipset _(always required)_.
