# Configure Development Environment

## Overview

- We have prepared four ways to set up the development environment for dirac_caspt2 program.
- The four ways are as follows.
  - [GitHub Codespaces](#github-codespaces)
  - [VSCode devcontainer](#vscode-devcontainer)
  - [docker compose](#docker-compose)
  - [Manual setup](#manual-setup)
- You need to do the following steps in any environment.
  - Fork the repository
  - Create a topic branch

### GitHub Codespaces
- You don't need anything other than a GitHub account.
- You can use it by following the steps below
  - Fork the repository
  - Create a topic branch
  - Move to the topic branch
  - Create a new Codespaces from Code → Codespaces
  - Wait a few minutes

- Video instruction

https://github.com/RQC-HU/dirac_caspt2/assets/103017367/36874fea-e47e-4afd-a7f9-6458782c8a39

### VSCode devcontainer
- You need Docker, docker compose, and VSCode. For more information, see the [VSCode official tutorial](https://code.visualstudio.com/docs/devcontainers/containers#_getting-started).
- You can use it by following the steps below
  - Fork the repository
  - Create a topic branch
  - Clone the forked repository
  - Move to the topic branch
  - Create a devcontainer by press F1 key and selecting "Dev Containers: Rebuild and Reopen in Container" from the command palette

- Video instruction

https://github.com/RQC-HU/dirac_caspt2/assets/103017367/8e98e1d2-8ef2-45b4-9852-023b035867cc

### docker compose
- You need Docker and docker compose. See the [official docker compose installation manual](https://docs.docker.com/compose/install/)
- You can use it by following the steps below
  - Fork the repository
  - Create a topic branch
  - Clone the forked repository
  - Move to the topic branch
  - Move to the .devcontainer directory
  - Build the container with docker compose up -d build
  - Enter the container with docker exec -it dirac-caspt2 /bin/bash
  - Install an editor that you like

- Video instruction

https://github.com/RQC-HU/dirac_caspt2/assets/103017367/9e4bf3fc-8047-4aa3-b523-723ef99d112e

### Manual setup
  - You need to set up all the requirements in the [README.md](https://github.com/RQC-HU/dirac_caspt2?tab=readme-ov-file#prerequisites-for-build).
