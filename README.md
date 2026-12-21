<p align="center">
    <a href="https://portfolio.rac3r4life.online">
        <img src="./readme-assets/logo.png" alt="Project / Site Logo" width="300" height="300">
    </a>
</p>

<p align="center">
    <a href="https://github.com/benhaube/network-portfolio/blob/main/LICENSE">
        <img alt="repository license badge" src="https://img.shields.io/github/license/benhaube/network-portfolio?label=License&logo=data%3Aimage%2Fsvg%2Bxml%3Bcharset%3Dutf-8%2C%253Csvg%2520xmlns%253D%2522http%253A%252F%252Fwww.w3.org%252F2000%252Fsvg%2522%2520width%253D%252224%2522%2520height%253D%252224%2522%2520viewBox%253D%25220%25200%252024%252024%2522%2520fill%253D%2522none%2522%2520stroke%253D%2522%25234cae4f%2522%2520stroke-width%253D%25222%2522%2520stroke-linecap%253D%2522round%2522%2520stroke-linejoin%253D%2522round%2522%2520class%253D%2522lucide%2520lucide-scale%2520preview-icon%2522%253E%253Cpath%2520d%253D%2522M12%25203v18%2522%252F%253E%253Cpath%2520d%253D%2522m19%25208%25203%25208a5%25205%25200%25200%25201-6%25200zV7%2522%252F%253E%253Cpath%2520d%253D%2522M3%25207h1a17%252017%25200%25200%25200%25208-2%252017%252017%25200%25200%25200%25208%25202h1%2522%252F%253E%253Cpath%2520d%253D%2522m5%25208%25203%25208a5%25205%25200%25200%25201-6%25200zV7%2522%252F%253E%253Cpath%2520d%253D%2522M7%252021h10%2522%252F%253E%253C%252Fsvg%253E&logoColor=%234cae4f&color=%234cae4f" style="vertical-align: middle">
    </a>
    &nbsp;
    <a href="https://github.com/benhaube/network-portfolio/commits/main/">
        <img alt="monthly commits badge" src="https://img.shields.io/github/commit-activity/m/benhaube/network-portfolio?label=Commit%20Activity&logo=data%3Aimage%2Fsvg%2Bxml%3Bcharset%3Dutf-8%2C%253Csvg%2520class%253D%2522lucide%2520lucide-git-commit%2522%2520xmlns%253D%2522http%253A%252F%252Fwww.w3.org%252F2000%252Fsvg%2522%2520viewBox%253D%25220%25200%252024%252024%2522%2520fill%253D%2522none%2522%2520stroke%253D%2522%25230091eb%2522%2520stroke-width%253D%25222%2522%2520stroke-linecap%253D%2522round%2522%2520stroke-linejoin%253D%2522round%2522%253E%253Ccircle%2520cx%253D%252212%2522%2520cy%253D%252212%2522%2520r%253D%25223%2522%2520%252F%253E%253Cline%2520x1%253D%25223%2522%2520x2%253D%25229%2522%2520y1%253D%252212%2522%2520y2%253D%252212%2522%2520%252F%253E%253Cline%2520x1%253D%252215%2522%2520x2%253D%252221%2522%2520y1%253D%252212%2522%2520y2%253D%252212%2522%2520%252F%253E%253C%252Fsvg%253E&color=0091eb" style="vertical-align: middle">
    </a>
    &nbsp;
    <a href="https://github.com/zensical/zensical/releases/latest">
        <img alt="zensical release badge" src="https://img.shields.io/github/v/release/zensical/zensical?logo=zensical&logoColor=FF9100&label=Zensical&color=FF9100" style="vertical-align: middle">
    </a>
    &nbsp;
    <a href="https://github.com/lucide-icons/lucide/releases/latest">
        <img alt="lucide icons release badge" src="https://img.shields.io/github/v/release/lucide-icons/lucide?logo=lucide&logoColor=f56565&label=Lucide%20Icons&color=f56565" style="vertical-align: middle">
    </a>
</p>

<p align="center">
  <a href="#clone-the-repo">Clone the Repository</a>
  ·
  <a href="#build-with-python">Build Using Python</a>
  ·
  <a href="#zensical-studio-for-vscode">Zensical Studio</a>
  ·
  <a href="#-special-thanks">Special Thanks</a>
</p>

<h1 align="center" style="color: #4CAE4F">
  Network Documentation & Portfolio
</h1>

This is my personal, self-hosted professional portfolio and network documentation website built with [Zensical](https://github.com/zensical/zensical). The website is hosted on my own server and exposed to the internet with a Cloudflare Tunnel. This repository is a mirror of the main repository on my self-hosted [Gitea](https://about.gitea.com/products/gitea/) server which has a CI/CD workflow that automatically builds and deploys the site when changes to the source files are pushed.

You can build your own network documentation website with the configuration, directory structure, custom icon libraries, and page templates provided in this code repository. Just fork the repo and replace the `*.md` files with your own created using the provided templates. The `zensical.toml` configuration file and customized CSS can be used for any Zensical project regardless of the page content. **Note:**&ensp;You will need to change the `.nav.yml` files to reflect the names of your own markdown files.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="readme-assets/index-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="readme-assets/index-light.png">
    <img alt="Screenshot of Index page" src="readme-assets/index-light.png" width="49%">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="readme-assets/asus-router-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="readme-assets/asus-router-light.png">
    <img alt="Screenshot of Asus Router page" src="readme-assets/asus-router-light.png" width="49%">
  </picture>
</p>

## Clone the Repo

``` bash
# Clone with HTTPS
git clone https://github.com/benhaube/network-portfolio.git
cd network-portfolio/

# Clone with SSH
git clone git@github.com:benhaube/network-portfolio.git
cd network-portfolio/
```

## Build With Python

### Setup Python Virtual Environment

``` bash
python -m venv .venv/
source .venv/bin/activate
```

### Install Zensical

``` bash
pip install zensical
```

### Install Plugins

| Plugin                                                                               | Role                                |
| :----------------------------------------------------------------------------------- | :---------------------------------- |
| [<code>mkdocs-awesome-nav</code>](https://github.com/lukasgeiter/mkdocs-awesome-nav) | Customize the navigation structure. |
| [<code>mkdocs-glightbox</code>](https://github.com/blueswen/mkdocs-glightbox)        | Create an image gallery.            |

``` bash
pip install mkdocs-awesome-nav mkdocs-glightbox
```

### Install Plugin Dependencies

The built-in optimize plugin optimizes PNG and JPG/JPEG images to save storage and bandwidth. It requires extra packages from your distribution's package manager to function, namely, **Cairo** and **pngquant**. Use the following commands to install the dependencies on your Debian / Ubuntu or Fedora / RHEL PC. See the [Image Processing](https://squidfunk.github.io/mkdocs-material/plugins/requirements/image-processing/) documentation for instructions if you are using **Windows** or **MacOS**.

> [!note]
> GitHub / Gitea Actions _(Ubuntu)_ does not require installing the Cairo packages, but does require installing pngquant.

#### Cairo Graphics

Debian / Ubuntu:

``` bash
sudo apt install libcairo2-dev libfreetype6-dev libffi-dev libjpeg-dev libpng-dev libz-dev
```

Fedora / RHEL:

``` bash
sudo dnf install cairo-devel freetype-devel libffi-devel libjpeg-devel libpng-devel zlib-devel
```

#### pngquant

Debian / Ubuntu:

``` bash
sudo apt install pngquant
```

Fedora / RHEL:

``` bash
sudo dnf install pngquant
```

### How to Upgrade

Run the following commands to upgrade Zensical and the required plugins to the latest version.

``` bash
# Upgrade Zenzical
pip install --upgrade --force-reinstall zensical

# Upgrade Plugins
pip install --upgrade --force-reinstall mkdocs-awesome-nav mkdocs-glightbox

# Upgrade `pip`
pip install --upgrade pip
```

#### Check Current Version

Run the following command to check the currently installed version of Zensical.

``` bash
pip show zensical
```

### Building / Serving the Site

Run the following commands to serve the site locally for testing and to build the site for deploying to a web server.

``` bash
# Serve the site for testing
zensical serve

# Build the site to deploy
zensical build
```

> [!tip]
> **Zensical** will create a new directory in the root of the repository named 'site' and build the site in that directory. Move the resulting `site/*` directory and its contents onto the Web server of your choice. Do **NOT** move any other source files or directories to the Web server.

## Zensical Studio for VSCode

[Zensical Studio](https://zensical.org/studio/) is the project-aware authoring environment for **Zensical** and **MkDocs** projects. It safely updates links, references, and redirects across your entire project when you rename, move, or split content. Your source files stay in Git – under your control.

### Features

- Python Markdown editing and accurate syntax highlighting, including nested content.
- Formatting and linting for python markdown files.
- Automatic link completion, broken link detection, preview links on hover.
- Navigate the content, search workspace symbols, and find references across the project.
- Live preview to see changes immediately.

### Install

Install Zensical Studio in VSCode and open your **Zensical** or **MkDocs** project. Zensical Studio automatically detects `zensical.toml` or `mkdocs.yml` and activates Python Markdown support for your documentation files.

1.  Open the command palette (<kbd>⌃ Ctrl</kbd> + <kbd>⇧ Shift</kbd> + <kbd>P</kbd>) and paste (<kbd>⌃ Ctrl</kbd> + <kbd>V</kbd>) the following command:

    ```
    ext install zensical.zensical-studio
    ```

2.  Confirm the extension is active and the Python Markdown language is active when you open a Markdown file. You can see this in the status bar in the bottom right of the screen. If you do not see a status bar, you can turn it on in **View** → **Appearance** → **Status Bar**.

> [!tip]
> You can also install the extension from the Linux command line:
> 
> ``` bash
> codium --install-extension zensical.zensical-studio
> ```

## 🙏🏻 Special Thanks

**[Google](https://fonts.google.com/)** &ndash; For their `Noto Sans` and `Noto Sans Mono` fonts.

- The fonts are used under the [SIL Open Font License](https://openfontlicense.org/open-font-license-official-text/).

**[Zensical](https://github.com/zensical/zensical)** &ndash; For their incredible open-source static website generator.

- Some of the Zensical source code has been modified and redistributed in this repository under the [MIT](https://github.com/zensical/zensical#MIT-1-ov-file) license.

**[Lucide](https://lucide.dev/)** &ndash; For their beautiful and modern icon library.

- Some Lucide icons are used, modified and redistributed in this repository under the [ISC and MIT](https://github.com/lucide-icons/lucide/blob/main/LICENSE) licenses.

**[Selfh.st](https://selfh.st/icons/)** &ndash; For their awesome, colorful brand icons.

- Some Selfh.st icons are used, modified and redistributed in this repository under the [Creative Commons Attribution 4.0](https://github.com/selfhst/icons/blob/main/LICENSE?ref=selfh.st) license.

**[Simple Icons](https://simpleicons.org/)** &ndash; For their monochrome brand icons.

- Some Simple Icons are used, modified and redistributed in this repository under the [CC0 1.0 Universal](https://github.com/simple-icons/simple-icons/blob/develop/LICENSE.md) license.

**[Mermaid.js](https://mermaid.js.org/)** &ndash; For building an amazing tool for rendering beautiful flowcharts.

- The Mermaid javascript is used under the [MIT](https://github.com/mermaid-js/mermaid/blob/develop/LICENSE) license.

**[VSCodium](https://vscodium.com/)** &ndash; For their excellent open-source, MIT-Licensed IDE that lacks Microsoft's spyware / telemetry. I have used it extensively for the development of this website, and daily in my projects and network administration.

**[Inkscape](https://inkscape.org/)** &ndash; For building an incredible piece of software for the FOSS community to create and edit SVG icons. Every SVG in this repository was edited in Inkscape.
