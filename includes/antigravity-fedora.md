<!-- 
Copyright (c) 2026 Benjamin Haube
SPDX-License-Identifier: ISC
-->

### :brands-antigravity:&ensp;Google Antigravity

![release badge](https://img.shields.io/github/v/tag/google-antigravity/antigravity-cli?sort=semver&label=antigravity-cli){ style="vertical-align: middle;" }

Google publishes official Linux binaries for both Antigravity apps as standalone archives without native package repositories. This repository packages them into standard RPM and DEB packages and provides an interactive installer for the complete suite. Unlike basic community scripts that download Google tarballs and manually unpack them into `/opt` without package manager integration.

[Antigravity for Linux&ensp;:brands-github:](https://github.com/x3m-industries/antigravity-packages){ .md-button }

#### Install Antigravity

1.  Add the RPM repository file to `/etc/yum.repos.d/`:

    ``` bash
    sudo curl -fsSL https://x3m-industries.github.io/antigravity-packages/rpm/antigravity.repo -o /etc/yum.repos.d/antigravity.repo
    ```

2.  Rebuild DNF package cache:

    ``` bash
    sudo dnf makecache --refresh
    ```

3.  Install Antigravity IDE & Hub via DNF:

    ``` bash
    sudo dnf install antigravity-ide antigravity
    ```

4.  Update anytime:

    ``` bash
    sudo dnf update antigravity-ide antigravity
    ```

#### Install Antigravity-CLI

1.  Download and run the Antigravity-CLI install script to install the native `agy` binary into the `~/.local/bin` directory:

    ``` bash
    curl -fsSL https://antigravity.google/cli/install.sh | bash
    ```

    !!! note

        Since the Antigravity-CLI binary is installed in the user-space _(`~/.local/bin`)_, the install script does not require superuser privileges. The same is true for updates with the built-in updater. The install script will automatically add `~/.local/bin` to the `$PATH`.

2.  Open a new shell and run the following command to confirm the installation was successful:

    ``` bash
    which agy && agy --version
    ```

    ``` shell-session { title="Example Output" }
    username@hostname:~$ which agy && agy --version
    ~/.local/bin/agy
    1.5.23
    ```

##### CLI Usage

``` bash
# Update antigravity-cli binary
agy update

# Launch interactive terminal session
agy

# Launch in a specific project directory
agy --add-dir ./my-project

# Run a prompt non-interactively
agy -p "Review this file for potential memory leaks"
```

#### Maintenance & Verification

The table below shows each individual component of Antigravity, the path to their binaries, how the binaries are managed, and what methods are used to update them.

| Component         | Binary Path                | Managed By                 | Update Method                           |
| :---------------- | :------------------------- | :------------------------- | :-------------------------------------- |
| `antigravity`     | `/usr/bin/antigravity`     | DNF _(`antigravity.repo`)_ | `sudo dnf upgrade` / `topgrade`         |
| `antigravity-ide` | `/usr/bin/antigravity-ide` | DNF _(`antigravity.repo`)_ | `sudo dnf upgrade` / `topgrade`         |
| `agy`             | `~/.local/bin/agy`         | Standalone binary          | `agy update` / auto-update / `topgrade` |
