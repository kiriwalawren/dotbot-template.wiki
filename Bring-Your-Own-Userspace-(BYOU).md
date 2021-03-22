This tutorial will help you get started with using the dotbot-template to create a quickly replicatable userspace. This tutorial assumes you have already followed the [Dotfiles Repository](./Dotfiles-Repository) tutorial.

The name of the game here is to use a docker container to house 90%-95% of our userspace dependencies and [Dotbot](https://github.com/anishathalye/dotbot) to configure the container host machine to use the container like a binary.

We can also use Dotbot to install any necessary GUI applications on the host for increased usability of our container (terminal emulator, for example).

We achieve a lot of great benefits from this approach:
- Minimal dependency installation on host
- Incredibly fast uptime on new machine
  - This is because most userspace dependency installation occurs in a build process and we publish our docker image to [Docker Hub](https://hub.docker.com)
- Multi-OS Friendly
  - Most of our userspace dependency management is moved to alpine linux
  - Except for a few things, we don't need to maintain userspace dependency installation across multiple operating systems

## Table of Contents
<!-- TOC GFM -->

- [Requirements](#requirements)
- [Getting Started](#getting-started)

<!-- /TOC -->

## Requirements
- Personal [dotfiles repository](./Dotfiles-Repository)
- [Docker Hub Account](https://hub.docker.com)

## Getting Started
1. Navigate to [dotbot-template](https://github.com/ecarlson94/dotbot-template) in your browser
1. Click on the green `Use this template` button
   - This will take you to the `Create a new repository` screen
1. Name your repository `userspace`
1. Click on the green `Create repository from template` button
1. Clone your new `userspace` repository locally
1. From a terminal at the root of your `userspace` repository, run `git add submodule https://github.com/OWNER/dotfiles meta/dotfiles`
1. Update the `DOTBOT_DIR` line in [./install-profile](https://github.com/ecarlson94/dotbot-template/blob/main/install-profile#L12) and [./install-standalone](https://github.com/ecarlson94/dotbot-template/blob/main/install-standalone#L12) to `DOTBOT_DIR="dotfiles/meta/dotbot"`
1. Remove the existing files from `./meta/profiles` and `./meta/configs`

