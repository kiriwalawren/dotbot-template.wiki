This tutorial will help you get started with using the dotbot-template to create a quickly replicatable userspace. This tutorial assumes you have already followed the [Dotfiles Repository](./Dotfiles-Repository) tutorial or already have a `Dotbot` based repository.

The name of the game here is to use a docker container to house 90%-95% of our userspace dependencies and [Dotbot](https://github.com/anishathalye/dotbot) to configure the container host machine to use the container like a binary.

We can also use Dotbot to install any necessary GUI applications on the host for increased usability of our container (terminal emulator, for example).

We achieve a lot of great benefits from this approach:
- Minimal dependency installation on host
- Incredibly fast uptime on new machine
  - This is because most userspace dependency installation occurs in a build process and we publish our docker image to [GitHub Container Registry](https://docs.github.com/en/packages/guides/about-github-container-registry)
- Multi-OS Friendly
  - Most of our userspace dependency management is moved to alpine linux
  - Except for a few things, we don't need to maintain userspace dependency installation across multiple operating systems

## Table of Contents

<!-- TOC GFM -->

- [Requirements](#requirements)
- [Getting Started](#getting-started)
- [Configuring the Build](#configuring-the-build)
  - [Primary GitHub Actions Workflow](#primary-github-actions-workflow)
    - [Adding secrets to the `userspace` repository](#adding-secrets-to-the-userspace-repository)
    - [On changes made in Personal Dotfiles Repo (Optional)](#on-changes-made-in-personal-dotfiles-repo-optional)
  - [Building On PR Creation (Optional)](#building-on-pr-creation-optional)
  - [Modifying Package Visibility](#modifying-package-visibility)
- [Creating the `Dockerfile`](#creating-the-dockerfile)
  - [Setup](#setup)
  - [Package Installation](#package-installation)
  - [User Configuration](#user-configuration)
  - [Dependency Installation](#dependency-installation)
    - [Automated zsh, vim, and tmux plugin installations](#automated-zsh-vim-and-tmux-plugin-installations)
  - [`Dockerfile` End](#dockerfile-end)
- [Container Host Configuration](#container-host-configuration)
  - [Download Docker Container](#download-docker-container)
  - [Shims](#shims)
    - [Dotfile Shim](#dotfile-shim)
    - [Bash Shims](#bash-shims)
  - [MacOS](#macos)
  - [Ubuntu Desktop](#ubuntu-desktop)
- [Resources](#resources)

<!-- /TOC -->

## Requirements
- [Personal Dotfiles Repository](./Dotfiles-Repository)
- A new [GitHub PAT](https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token) for the GitHub Container Registry with the following permissions:
  - `write:packages`
  - `read:packages`
  - `delete:packages`

## Getting Started
1. Navigate to [dotbot-template](https://github.com/ecarlson94/dotbot-template) in your browser
1. Click on the green `Use this template` button
   - This will take you to the `Create a new repository` screen
1. Name your repository `userspace`
1. Check the box that reads "Include all branches"
1. Click on the green `Create repository from template` button
1. Clone your new `userspace` repository locally
1. From a terminal at the root of your `userspace` repository, run the following commands:
   - `git fetch origin userspace`
   - `git checkout userspace`
   - `git submodule add https://github.com/OWNER/dotfiles meta/dotfiles`
   - `git add -A`
   - `git commit -m "add dotfiles submodule"`
   - `git branch -D main`
   - `git checkout -b main`
   - `git push -f origin main`
   - `git push -f origin :userspace`
1. Remove the existing files from `./meta/profiles` and `./meta/configs`
1. Commit and push your changes

## Configuring the Build
The first thing we are going to do is configure a build process using [GitHub Actions](https://github.com/features/actions).
This is a longer tutorial, and we want to make sure that we are building successfully as we mosey along.

### Primary GitHub Actions Workflow

1. Create a new directory called `./.github/workflows` at the root of your `userspace` repository
1. Create a new file in `./.github/workflows` called `publish-docker-image.yml`
1. Open `./github/workflows/publish-docker-image.yml` in your editor of choice

First, we need to name the work flow and define our trigger. We want our build process to trigger anytime a change to main is detected.
Add the following lines to `publish-docker-image.yml`
```yml
name: Publish Docker Image
on:
  push:
    branches:
      - main
```

Secondly, we need to define our job for this workflow. Our job will consist of four setup steps, and a final build and push step:
1. Checkout the repo
1. Generate docker tag metadata
1. Setup QEMU
1. Setup Docker Buildx
1. Login to Docker Hub
1. Build and push image
Add the following lines to your `publish-docker-image.yml` file:
```yml

jobs:
  push_to_registry:
    name: Push docker image to container registry
    runs-on: ubuntu-latest
    steps:
      - name: Checkout the repo
        uses: actions/checkout@v2

      - name: Docker meta
        id: meta
        uses: crazy-max/ghaction-docker-meta@v2
        with:
          # list of Docker images to use as base name for tags
          images: |
            ghcr.io/${{ github.repository_owner }}/${{ github.event.repository.name }}
      - name: Set up QEMU
        uses: docker/setup-qemu-action@v1
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v1

      - name: Login to Docker Hub
        uses: docker/login-action@v1
        with:
          username: ${{ github.repository_owner }}
          password: ${{ secrets.CONTAINER_REGISTRY_PAT }}

      - name: Build and push
        uses: docker/build-push-action@v2
        with:
          context: .
          platforms: linux/amd64
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.output.labels }}

```

#### Adding secrets to the `userspace` repository
Now we need to add some secrets to our repository for the variable interpolation in our workflow file (`${{ secrets.CONTAINER_REGISTRY_PAT }}`, etc).

1. Navigate to your `userspace` repository in your browser
1. Navigate to `Settings -> Secrets` and add the following secrets using the `New repository secret` button
   - `CONTAINER_REGISTRY_PAT` - The new PAT acquired from the [Requirements](#requirements)

#### On changes made in Personal Dotfiles Repo (Optional)
We can also trigger our container to build on changes made to our personal dotfiles repo by following these steps:

1. Modify your `./github/workflow/publish-docker-image.yml` with the following changes
   ```diff
   name: Publish Docker Image
   on:
   +  repository_dispatch:
   +    types:
   +      - build_userspace
     push:
       branches:
         - main

   jobs:
     push_to_registry:
       name: Push Docker image to container registry
       runs-on: ubuntu-latest
       steps:
   +      - uses: haya14busa/action-cond@v1
   +        id: branch
   +        with:
   +          cond: ${{ github.event.client_payload.branch == null }}
   +          if_true: ''
   +          if_false: ${{ github.event.client_payload.branch }}
   +
         - name: Checkout the repo
           uses: actions/checkout@v2
   +        with:
   +          ref: ${{ steps.branch.outputs.value }}

         - name: Docker meta
           id: meta
           uses: crazy-max/ghaction-docker-meta@v2
           with:
             # list of Docker images to use as base name for tags
             images: |
               ghcr.io/${{ github.repository_owner }}/${{ github.event.repository.name }}
         - name: Set up QEMU
           uses: docker/setup-qemu-action@v1
         - name: Set up Docker Buildx
           uses: docker/setup-buildx-action@v1

         - name: Login to GitHub Container Registry
           uses: docker/login-action@v1
           with:
             registry: ghcr.io
             username: ${{ github.repository_owner }}
             password: ${{ secrets.CONTAINER_REGISTRY_PAT }}

         - name: Build and push
           uses: docker/build-push-action@v2
           with:
             context: .
             platforms: linux/amd64
             push: true
             tags: ${{ steps.meta.outputs.tags }}
             labels: ${{ steps.meta.output.labels }}
   ```
1. Add dynamic
1. Create a new [GitHub PAT](https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token) with the following permissions:
   - `repo` - Full control of private repositories
1. Navigate to your personal dotfiles repository in your browser
1. Navigate to `Settings -> Secrets` and add the following secrets using the `New repository secret` button
   - `PAT_TOKEN` - The token GitHub PAT created previously
   - `PAT_USERNAME` - Your GitHub username
1. Open a terminal and navigate to your `dotfiles` repository
1. Create a folder called `./.github/workflows`
1. Create a new file in `./github/workflows` called `trigger-userspace-build.yml` with the following content:
   ```yml
   name: Trigger Userspace Container Build
   on:
     push:
       branches:
         - main

   jobs:
     trigger_container_build:
       name: Trigger Userspace Container Build
       runs-on: ubuntu-latest
     steps:
       - name: Trigger BYOB Container Build
         uses: peter-evans/repository-dispatch@v1
         with:
           token: ${{ secrets.PAT_TOKEN }}
           repository: ${{ secrets.PAT_USERNAME }}/userspace
           event-type: build_userspace
           client-payload: '{"branch": "main"}'

   ```

This will trigger a userspace container build everytime you push a change to the `main` branch of your `dotfiles` repository.

### Building On PR Creation (Optional)

1. Modify the `on:` declaration of `./github/workflow/publish-docker-image.yml` to include the following changes
   ```diff
   ...
   on:
     push:
       branches:
         - main
     repository_dispatch:
       types:
         - build_userspace
   +  pull_request:
   +    branches:
   +      - main
   ...
   ```

This will build and publish a new image with the `pr-#` tag whenever a PR is created against the `main` branch.

### Modifying Package Visibility
:warning:This is required to access your container without authentication/authorization.:warning:

After your first package has been created, change the visibility of your package to public within the settings of your package (https://github.com/users/<owner\>/packages/container/userspace/settings)


## Creating the `Dockerfile`
Now that we have created our build process, we'll create our Dockerfile. Our `Dockerfile` will be where we house our userspace dependencies.
These will be terminal programs like `zsh`, `neovim`, `tmux`, and `fzf`. Create a file called `Dockerfile` at the root of your `userspace` repository.

### Setup
First, we need to define our image base. To do that, add the following lines to your `Dockerfile`:
```dockerfile
FROM alpine:latest
MAINTAINER <FirstName> <LastName>
LABEL maintainer "<FirstName> <LastName> <<email@mail.com>>"
LABEL org.opencontainers.image.source https://github.com/<owner>/<userSpaceRepoName>
```
Be sure to replace anything in angle brackets (one pair should stay for email).

_Pro Tip:_ If you plan to use `tmuxinator`, use `FROM ruby:alpine` instead

Second, we are going to define several variables and set our user to root for the next commands. Add the following to your `Dockerfile`
```dockerfile

ARG user=<pick a username>
ARG group=wheel
ARG uid=1000
ARG dotfiles=dotfiles.git
ARG userspace=userspace.git
ARG vcsprovider=github.com
ARG vcsowner=<Your GitHub Username>

USER root
```
Be sure to replace anything in angle brackets.

### Package Installation
Now, we are going install our core userspace dependencies using `apk`. For our use case, these will be some typical linux dependencies, `neovim`, `zsh`, `git`, and `docker`.
Any time you need to add a new dependency through a package manager, it will be added to this section.
Add the following lines to your `Dockerfile`:
```dockerfile

RUN \
    echo "http://dl-cdn.alpinelinux.org/alpine/edge/testing" >> /etc/apk/repositories && \
    apk upgrade --no-cache && \
    apk add --update --no-cache \
        sudo \
        autoconf \
        automake \
        libtool \
        nasm \
        ncurses \
        ca-certificates \
        libressl \
        bash-completion \
        cmake \
        ctags \
        file \
        curl \
        build-base \
        gcc \
        coreutils \
        wget \
        neovim \
        git git-doc \
        zsh \
        docker \
        docker-compose
```

### User Configuration
Next, we need to create a new user to run the container as and clone our `dotfiles` and `userspace` repositories.
Add the following to your `Dockerfile`:
```dockerfile

RUN \
    echo "%${group} ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers && \
    adduser -D -G ${group} ${user} && \
    addgroup ${user} docker

COPY ./ /home/${user}/.userspace/
RUN \
    git clone --recursive https://${vcsprovider}/${vcsowner}/${dotfiles} /home/${user}/.dotfiles && \
    chown -R ${user}:${group} /home/${user}/.dotfiles && \
    chown -R ${user}:${group} /home/${user}/.userspace
    # For advanced configuration where you would do ssh-agent and gpg-agent passthrough
    # cd /home/${user}/.userspace && \
    # git remote set-url origin git@${vcsprovider}:${vcsowner}/${userspace} && \
    # cd /home/${user}/.dotfiles && \
    # git remote set-url origin git@${vcsprovider}:${vcsowner}/${dotfiles}
```
:warning: `gpg-agent` and `ssh-agent` passthrough is still a work in progress. May not work as intended. :warning:

### Dependency Installation
Our next section will be run as the new user we just created and will contain things we want to install that wouldn't or can't be installed with a package manager.
Examples would include: `dotfiles`, `vim-plugins`, `zsh-plugins`, `fzf`, `github cli`, `tmuxinator`, among many others.
For now, we will just install our dotfiles:
```dockerfile
USER ${user}
RUN \
    cd $HOME/.dotfiles && \
    ./install-profile default
```

#### Automated zsh, vim, and tmux plugin installations
One of the best things about this container process is that we can also use the automated build to pre-install plugin dependencies and plugins for different programs we use.
We can do this by replacing our 3rd `RUN` command within our `Dockerfile` with the following:
```dockerfile
RUN \
    cd $HOME/.dotfiles && \
    ./install-profile default && \
    cd $HOME/.userspace && \
    ./install-standalone \
        zsh-dependencies \
        zsh-plugins \
        vim-dependencies \
        vim-plugins \
        tmux-plugins
```
Where `zsh-dependencies`, `zsh-plugins`, `vim-dependencies`, `vim-plugins`, and `tmux-plugins` are `YAML` files located in the `./meta/configs` folder of your `userspace` repository

Here are some examples of how this can be accomplished:
- [`./meta/configs/zsh-dependencies.yaml`](https://github.com/ecarlson94/dev-container/blob/main/meta/configs/zsh-dependencies.yaml)
- [`./meta/configs/zsh-plugins.yaml`](https://github.com/ecarlson94/dev-container/blob/main/meta/configs/zsh-plugins.yaml)
- [`./meta/configs/vim-dependencies.yaml`](https://github.com/ecarlson94/dev-container/blob/main/meta/configs/vim-dependencies.yaml)
- [`./meta/configs/vim-plugins.yaml`](https://github.com/ecarlson94/dev-container/blob/main/meta/configs/vim-plugins.yaml)
- [`./meta/configs/tmux-plugins.yaml`](https://github.com/ecarlson94/dev-container/blob/main/meta/configs/tmux-plugins.yaml)

Keep in mind, some of these may require you to add additional packages to be managed via your first `RUN` command in your `Dockerfile`.

### `Dockerfile` End
We want our command history to persist outside the lifecycle of the container. So, lets add an environment variable to manually set the `histfile` location:
```dockerfile

ENV HISTFILE=/config/.history
```

Lastly, we'll add an empty `CMD` command
```dockerfile

CMD []
```

## Container Host Configuration
Now that we have created our docker container, it is time to configure the host from which we will actually use the container. For the sake of this tutorial, we will cover MacOS and Ubuntu Desktop host configuration.
We will be installing [Alacritty](https://github.com/alacritty/alacritty) (cross-platform terminal emulator) on the host systems, setting up shims to help us use the container we created, and pre-downloading our docker container.

### Download Docker Container
We will use Dotbot to pre-download our container image.

Create a file in `./meta/configs` called `download-userspace.yaml` with the following content:
```yaml
- shell:
    - [ docker pull <Docker Hub Username>/userspace:latest, Downloaiding dotfiles container... ]
```
Be sure to replace `<Docker Hub Username>`.

### Shims
We will be using shims in two forms to help us create a seamless experience between the container and the container host.

#### Dotfile Shim
Our dotfile shims will create symlinks between our container host and our `dotfiles` submodule inside our `userspace` repository.

Create a file in `./meta/configs` called `host-dotfiles.yaml` with the following content:
```yaml
- shell:
  - [ cd meta/dotfiles && ./install-standalone alacritty, Configuring host dotfiles... ]
```

#### Bash Shims
We will use bash shims to allow us to invoke programs from within the container as if they were binaries on the host machine.

1. From the root of your `userspace` repository, create a folder called `shims`
1. Create file in `./shims` called `shim.sh` with the following content:
   ```bash
   #!/bin/bash

   sudo docker run -it --rm \
     -w "$HOME" \
     -v "$HOME/.userspace":/userspace \
     -v $PWD:/cwd \
     -v $HOME/.config:/config:rw \
     -v /var/run/docker.sock:/var/run/docker.sock \
     -u `id -u` \
     ghcr.io/<owner>/userspace:main "$@"
   ```
   - Be sure to replace `<owner>` with the owner of the userspace repo (e.g. your GitHub username)
   - The last volume mapping allows you to use `sudo docker` from within the container and interact with the host docker socket
   - If you want `ssh-agent` and `gpg-agent` passthrough use this content instead:
     ```bash
     #!/bin/bash

     eval $(which ssh-agent)
     export GPG_TTY=$TTY
     export SSH_AUTH_SOCK=$(gpgconf --list-dirs agent-ssh-socket)
     echo UPDATESTARTUPTTY | gpg-connect-agent > /dev/null
     gpgconf --launch gpg-agent

     sudo docker run -it --rm \
       -v "$HOME/Documents:/Documents" \
       -w "$HOME" \
       -v "$HOME/.dotfiles":/dotfiles \
       -v $PWD:/cwd \
       -v $HOME/.config:/config:rw \
       -v /var/run/docker.sock:/var/run/docker.sock \
       -v ${HOME}/.gnupg/:/.gnupg/:ro \
       -v /run/user/$(id -u)/:/run/user/$(id -u)/:ro \
       -v $SSH_AUTH_SOCK:$SSH_AUTH_SOCK \
       -e SSH_AUTH_SOCK=$SSH_AUTH_SOCK \
       -u `id -u` \
       ghcr.io/<owner>/userspace:main "$@"
     ```
     - :warning: `gpg-agent` and `ssh-agent` passthrough is still a work in progress. May not work as intended. :warning:
1. Create a file in `./shims` called `zsh.sh` with the following content:
   ```bash
   #!/bin/bash

   shim zsh "$@"
   ```
1. Create a file in `./meta/configs` called `shims.yaml` with the following content:
   ```yaml
   - link:
       /usr/bin/zsh: shims/zsh.sh
       /usr/bin/shim: shims/shim.sh
   ```

Since our `dotfiles/alacritty/alacritty.yml` file is configured to use `zsh` when started, it will actually invoke the symlink shim we just created.
Once we have started alacritty, we will be connected to a terminal inside the container. From there, invoke commands normally.

### MacOS
MacOS configuration is pretty simple.

1. Create a file at the root of your `userspace` repository called Brewfile.mac with the following content:
   ```
   tap "homebrew/bundle"
   tap "homebrew/cask"
   tap "homebrew/core"
   brew "git"
   cask "alacritty"
   cask "docker"
   ```
1. Create a file in `./meta/config` called `hombrew.yaml` with the following content:
   ```yaml
   - shell:
       -
         command: "yes | /bin/bash -c \"$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)\""
         description: Installing Homebrew
         stdin: true
         stdout: true
       - [ brew bundle --file Brewfile.mac, Install dependencies]
   ```
1. Create a file in `./meta/profiles` called `mac` with the following content:
   ```
   host-dotfiles
   shims-sudo
   homebrew
   download-userspace
   ```
1. From a terminal on your mac, run `./install-profile mac`
1. Start `Alacritty`

### Ubuntu Desktop
Ubuntu Desktop configuration is a bit more involved. However, it is a lot less complicated than it would be without our userspace container.

1. From the root of your `userspace` repository, run `git add submodule https://github.com/alacritty/alacritty meta/alacritty`
1. Create a folder at the root of your `userspace` repository called `alacritty`
1. Create a file in `./alacritty` called `build.sh` with the following content:
   ```bash
   #!/usr/bin/env bash

   cd meta/alacritty
   export PKG_CONFIG_PATH=/usr/lib/x86_64-linux-gnu/pkgconfig
   rustup default stable
   cargo build --release
   cp target/release/alacritty /usr/local/bin
   cp extra/logo/alacritty-term.svg /usr/share/pixmaps/Alacritty.svg
   desktop-file-install extra/linux/Alacritty.desktop
   cd ../../
   ```
1. Create a file in `./meta/configs` called `alacritty-cargo.yaml` with the following content:
   ```yaml
   - shell:
       - [ ./alacritty/build.sh, Building Alacritty...]
   ```
1. Create a file in `./meta/configs` called `alacritty-ubuntu-deps.yaml` with the following content:
   ```yaml
   - shell:
       - apt install -y snapd
       - snap install rustup --classic
       - apt-get update
       - rustup override set stable
       - rustup update stable
       - apt-get install -y cmake pkg-config libfreetype6-dev libfontconfig1-dev libxcb-xfixes0-dev python3
   ```
1. Create a file in `./meta/configs` called `ubuntu-deps.yaml` with the following content:
   ```yaml
   - shell:
     - apt update
     - apt upgrade -y
     - apt-get update
     - apt-get upgrade -y
     - [ snap install docker && groupadd -f docker && usermod -aG docker $USER, Installing docker... ]
   ```
1. Create a file in `./meta/profiles` called `ubuntu-desktop` with the following content:
   ```
   host-dotfiles
   shims-sudo
   ubuntu-deps-sudo
   download-userspace-sudo
   alacritty-ubuntu-deps-sudo
   alacritty-cargo-sudo
   ```
1. From the root of your `userspace` repository, run `./install-profile ubuntu`
1. Start `Alacritty`

## Resources
- `Dotfiles Repository` - [ecarlson94/dotfiles](https://github.com/ecarlson94/dotfiles)
- `BYOU` - [ecarlson94/userspace](https://github.com/ecarlson94/userspace)
- [`Dotbot Directives`](https://github.com/anishathalye/dotbot#directives)
