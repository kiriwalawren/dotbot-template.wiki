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
- [Configuring the Build](#configuring-the-build)
   - [Primary GitHub Actions Workflow](#primary-github-actions-workflow)
      - [Adding secrets to the `userspace` repository](#adding-secrets-to-the-userspace-repository)
      - [On changes made in Personal Dotfiles Repo (Optional)](#on-changes-made-in-personal-dotfiles-repo-optional)
   - [Building On PR Creation (Optional)](#building-on-pr-creation-optional)

<!-- /TOC -->

## Requirements
- [Personal Dotfiles Repository](./Dotfiles-Repository)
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

## Configuring the Build
The first thing we are going to do is configure a build process using [GitHub Actions](https://github.com/features/actions)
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
1. Setup QEMU
1. Setup Docker Buildx
1. Login to Docker Hub
1. Build and push image
Add the following lines to your `publish-docker-image.yml` file:
```yml

jobs:
  push_to_registry:
    environment: prod
    name: Push docker image to container registry
    runs-on: ubuntu-latest
    steps:
      - name: Checkout the repo
        uses: actions/checkout@v2
        with:
          ref: 'main'
      - name: Set up QEMU
        uses: docker/setup-qemu-action@v1
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v1

      - name: Login to Docker Hub
        uses: docker/login-action@v1
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Build and push
        uses: docker/build-push-action@v2
        with:
          context: .
          platforms: linux/amd64
          push: true
          tags: |
            ${{ secrets.DOCKERHUB_USERNAME }}/userspace:${{ secrets.DOCKER_TAG }}

```

#### Adding secrets to the `userspace` repository
Now we need to add some secrets to our repository for the variable interpolation in our workflow file (`${{ secrets.DOCKERHUB_TOKEN }}`, etc).

1. Create a `New Access Token` on your [Docker Hub Account](https://hub.docker.com/settings/security)
1. Navigate to your `userspace` repository in your browser
1. Navigate to `Settings -> Environments`
1. Click on the `New environment` button
1. Name the environment `prod` and click `Configure environment`
1. On the new page, add the following secrets using the `Add Secret` link at the bottom of the page
   - `DOCKER_TAG` - `latest`
1. Navigate to `Settings -> Secrets` and add the following secrets using the `New repository secret` button
   - `DOCKER_TAG` - `dev`
   - `DOCKERHUB_TOKEN` - Token acquired from Step 1
   - `DOCKERHUB_USERNAME` - Your [Docker Hub](https://hub.docker.com/) username

#### On changes made in Personal Dotfiles Repo (Optional)
We can also trigger our container to build on changes made to our personal dotfiles repo by following these steps:

1. Modify the `on:` declaration of `./github/workflow/publish-docker-image.yml` to look like the following
   ```yml
   ...
   on:
     push:
       branches:
         -main
     repository_dispatch:
       types:
         - build_userspace

   ...
   ```
1. Create a new [GitHub PAT](https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token) with the following permissions:
   - `repo` - Full control of private repositories
1. Navigate to your personal dotfiles repository in your browser
1. Navigate to `Settings -> Secrets` and add the following secrets using the `New repository secret` button
   - `PAT_TOKEN` - The token GitHub PAT created previously
   - `PAT_USERNAME` - Your GitHub username
1. Open a terminal and navigate to your `dotfiles` repository
1. Create a folder called `./.github/workflows`
1. Create a new file in `./github/workflows` called `trigger-userspace-build.yml` with the following content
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
         - name: Trigger Userspace Container Build
           run: |
             curl -XPOST -u "${{ secrets.PAT_USERNAME}}:${{secrets.PAT_TOKEN}}" -H "Accept: application/vnd.github.everest-preview+json" -H "Content-Type: application/json" https://api.github.com/repos/ecarlson94/dev-container/dispatches --data '{"event_type": "build_userspace_container"}'

   ```

This will trigger a userspace container build everytime you push a change to the `main` branch of your `dotfiles` repository.

### Building On PR Creation (Optional)
If you would like your build to trigger when a PR is created, create a file in `./.github/workflows` called `publish-docker-image-development.yml` with the following content:
```yml
name: Publish Docker Image (Development)
on:
  pull_request:
    branches:
      - main

jobs:
  push_to_registry_dev:
    name: Push Docker image to container registry
    runs-on: ubuntu-latest
    steps:
      - name: Checkout the repo
        uses: actions/checkout@v2
      - name: Set up QEMU
        uses: docker/setup-qemu-action@v1
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v1

      - name: Login to Docker Hub
        uses: docker/login-action@v1
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Build and push
        uses: docker/build-push-action@v2
        with:
          context: .
          platforms: linux/amd64
          push: true
          tags: |
            ${{ secrets.DOCKERHUB_USERNAME }}/userspace:${{ secrets.DOCKER_TAG }}

```

This will build and publish a new image with the `dev` tag whenever a PR is created against the `main` branch.

