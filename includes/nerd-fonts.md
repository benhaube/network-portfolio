<!-- 
Copyright (c) 2026 Benjamin Haube
SPDX-License-Identifier: ISC
-->

??? nerd "Nerd Fonts"

    The [Starship](https://starship.rs){ external-link } terminal prompt and [Fastfetch](https://github.com/fastfetch-cli/fastfetch){ external-link } login presets require a "Nerd Font" to function properly. The Nerd Fonts project patches open-source, developer targeted _(monospace)_ fonts with a large number of glyphs _(icons)_ from popular ‘iconic fonts’ such as [Font Awesome](https://github.com/FortAwesome/Font-Awesome){ external-link }, [Devicons](http://vorillaz.github.io/devicons/){ external-link }, [Octicons](https://github.com/github/octicons){ external-link }, and others.

    :symbols-download:&ensp;**Download & Install**

    : You can download a Nerd Font from the official [Nerd Fonts](https://www.nerdfonts.com/){ external-link } website. I prefer `NotoMono NerdFont` and `JetBrainsMono NerdFont`. Once you install a Nerd Font on your system, you can set the font in your terminal application to render the Starship and Fastfetch symbols.  

    : On the Fedora-based PCs, you can install Nerd Fonts directly from the [Terra](https://terrapkg.com/){ external-link } package repository. After adding the repository to the DNF package manager the fonts can be installed individually, or you can install every Nerd Font at once with a single command. Use the commands below as a reference.

        ``` bash { title="Search Available" }
        sudo dnf search *-nerd-fonts
        ```

        ``` bash { title="Individual Nerd Font" }
        sudo dnf install noto-nerd-fonts.noarch
        ```

        ``` bash { title="Every Nerd Font" }
        sudo dnf install nerd-fonts.noarch
        ```

    ---

    The `starship.toml` configuration file on this page contains the UTF-8 codes for the symbols, however because this site does not include a compatible Nerd Font they will not be rendered.
