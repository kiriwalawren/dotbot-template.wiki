This tutorial will help you get started with using the dotbot-template to create a personal dotfiles repository backed by [Dotbot](https://github.com/anishathalye/dotbot).
This tutorial will only cover dotfiles and symlink management. For userspace dependency management, see [Bring Your Own Userspace (BYOU)](./Bring-Your-Own-Userspace-(BYOU))

## Table of Contents
<!-- TOC GFM -->

- [Getting Started](#getting-started)
- [Making it Your Own](#making-it-your-own)
- [What now?](#what-now)
- [Resources](#resources)

<!-- /TOC -->

## Getting Started
1. Navigate to [dotbot-template](https://github.com/ecarlson94/dotbot-template) in your browser
1. Click on the green `Use this template` button
   - This will take you to the `Create a new repository` screen
1. Name your repository `dotfiles`
1. Click on the green `Create repository from template` button
1. Clone your new `dotfiles` repository locally
1. From a terminal at the root of your `dotfiles` repository, run `git submodule add https://github.com/anishathalye/dotbot meta/dotbot`
1. Remove the existing files from `./meta/profiles` and `./meta/configs`

## Making it Your Own
Now it is time for the fun part. We will add our first dotfile configuration. This tutorial will use `vim`, `zsh`, and `alacritty` as our first dotfiles.
A good practice from an organizational standpoint is to create a separate folder at the root of our `dotfiles` repository for each program we want to manage dotfiles.

1. At the root of your `dotfiles` repository, create the following folders
   - `vim` - terminal editor
   - `zsh` - bash alternative
   - `alacritty` - Hardware accelerated terminal emulator
1. Create a new file inside `./vim` called `vimrc`
1. Create a new file inside `./zsh` called `zshrc`
1. Create a new file inside `./alacritty` called `alacritty.yml` with the following content
   ```yml
   shell:
     program: /bin/zsh
     args:
       - --login
   ```
1. Create a new file inside `./meta/configs` called `vim.yaml` (must be `.yaml`, not `.yml`) and add the following content
   ```yml
   - link:
     $HOME/.vimrc: vim/vimrc
   ```
1. Create a new file inside `./meta/configs` called `zsh.yaml` (must be `.yaml`, not `.yml`) and add the following content
   ```yml
   - link:
     $HOME/.zshrc: zsh/zshrc
   ```
1. Create a new file inside `./meta/configs` called `zsh.yaml` (must be `.yaml`, not `.yml`) and add the following content
   ```yml
   - link:
     $HOME/.config: alacritty
   ```
1. From a terminal at the root of your `dotfiles` repository, run `./install-standalone vim zsh`

If you want to use this configuration as part of a machine specific setup, follow these steps:
1. Create a new file in `./meta/profiles` called `default` and add the following content
   ```
   vim
   zsh
   ```
   - If you want to run a config as a sudoer, add `-sudo` to the config (`vim-sudo` instead of `vim`)
     - This is more relevant when building a [BYOU](./Bring-Your-Own-Userspace-(BYOU))
   - You can add as many configs here as you like (config name without the `.yaml`)
1. From a terminal at the root of your `dotfiles` repository, run `./install-profile default`

Your done! Don't forget to update your `README.md`, commit your changes, and push them up!

## What now?
"This is cool and all, but it doesn't automate enough", you say? Head over to [Bring Your Own Userspace (BYOU)](./Bring-Your-Own-Userspace-(BYOU)) to learn how to configure your entire userspace dependencies installation.

With this setup, you can have a new machine entirely configured in as little as 5 minutes! And it is friendly for multi-OS users!

## Resources
For full end-to-end examples of these tutorials, review the following repositories
- `Dotfiles Repository` - [ecarlson94/dotfiles](https://github.com/ecarlson94/dotfiles)
- [`Dotbot Directives`](https://github.com/anishathalye/dotbot#directives)
