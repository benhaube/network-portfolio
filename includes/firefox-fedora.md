<!-- 
Copyright (c) 2026 Benjamin Haube
SPDX-License-Identifier: ISC
-->

### :brands-firefoxbrowser:&ensp;Mozilla Firefox

![release badge](https://img.shields.io/flathub/v/org.mozilla.firefox?label=Release&color=FF7139){ style="vertical-align: middle;" }

Fedora Linux comes with Firefox installed and set as the default web browser, however, the RPM package from the Fedora package repository is built and packaged by the Fedora team, and it includes modifications to the source code. Instead of using Fedora's version of Firefox we add the official [Mozilla RPM](https://support.mozilla.org/en-US/kb/install-firefox-linux#w_install-firefox-rpm-package-for-fedora-based-rhel-and-its-derivations-recommended){ external-link } package repository, and replace the Firefox package with the official package from Mozilla.

[Firefox on Linux&ensp;:brands-mozilla:](https://support.mozilla.org/en-US/kb/install-firefox-linux#w_install-firefox-deb-package-for-debian-based-distributions){ .md-button }

#### Add Repo & Install

1.  Add Firefox RPM repository through the DNF package manager:

    ``` bash
    sudo dnf config-manager addrepo --id=mozilla \
    --set=baseurl=https://packages.mozilla.org/rpm/firefox \
    --set=gpgkey=https://packages.mozilla.org/rpm/firefox/signing-key.gpg \
    --set=gpgcheck=1 --set=repo_gpgcheck=0 --set=priority=10
    ```

2.  Rebuild DNF package cache:

    ``` bash
    sudo dnf makecache --refresh
    ```

3.  Replace Firefox from the Fedora repository with the Mozilla version:

    ``` bash
    sudo dnf swap firefox firefox --from-repo=mozilla --allowerasing
    ```
