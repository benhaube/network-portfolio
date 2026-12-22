<!-- 
Copyright (c) 2026 Benjamin Haube
SPDX-License-Identifier: ISC
-->

### :symbols-rotate-cw-clock:&ensp;Topgrade

![release badge](https://img.shields.io/github/v/release/topgrade-rs/topgrade?label=Release){ style="vertical-align: middle;" }

Keeping your system up-to-date usually involves invoking multiple package managers. This results in big, non-portable shell one-liners saved in your shell. To remedy this, Topgrade detects which tools you use and runs the appropriate commands to update them.

[Topgrade&ensp;:brands-github:](https://github.com/topgrade-rs/topgrade){ .md-button }

1.  Add the [Terra](https://terrapkg.com/){ external-link } RPM package repository:

    !!! note

        The below command uses `--nogpgcheck` because it must fetch the package repo from the origin server. Once the keys are installed all further packages installed from Terra will be verified against the key. If preferable, you can download and inspect the RPMs yourself first.

    ``` bash linenums="1"
    sudo dnf install --nogpgcheck --repofrompath 'terra,https://repos.fyralabs.com/terra$releasever' terra-release terra-gpg-keys
    ```

2.  Install the latest version of Topgrade:

    ``` bash
    sudo dnf install topgrade
    ```

3.  Run the `topgrade` command to test the upgrade functionality:

    ``` bash
    topgrade
    ```

    ??? note

        You do not need to run the `topgrade` command with `sudo`. Topgrade will ask for superuser privileges when it needs them.

        If Topgrade runs into an issue while updating packages from a certain package manager _(e.g., `npm` or `pipx`)_ it will print the error and the appropriate fix. At the end of the Topgrade update process it shows a summary with each package manager and its update results.

        ``` shell-session { title="Example" }
        ── 10:14:35 - Summary ──────────────────────────────────────────────────────────
        System update: OK
        config-update: OK
        toolbx: OK
        Firmware: OK
        Flatpak: OK
        Gear Lever: OK
        cargo: OK
        pipx: OK
        VSCodium extensions: OK
        pip3: OK
        tldr: OK
        npm: OK
        Containers: OK
        Certbot: OK
        uv: OK
        Antigravity CLI: OK
        ```
