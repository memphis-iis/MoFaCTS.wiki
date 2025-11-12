# Building MoFaCTS from Source

**Last Updated:** 2025-01-12 | **For:** Developers | **Level:** Advanced | **Version:** Meteor 3.3.2+

> 💡 **New to installation?** Check the [Installation Guide](Getting-Started-Installation) to choose the right installation type.

---

## 📋 Overview

This guide covers building custom Docker images from the MoFaCTS source code. Use this if you've modified the code and need to create your own deployment images.

**Source repository:** https://github.com/memphis-iis/mofacts

**Docker deployment files:** https://github.com/memphis-iis/mofacts-docker

---

## Prerequisites

Before you proceed, make sure you have the following installed on your system:

- Docker: [Install Docker](https://docs.docker.com/get-docker/)
- Docker Compose: [Install Docker Compose](https://docs.docker.com/compose/install/)

You must also have a docker hub account to share your container or deploy it remotely. [Docker Hub Signup Link](https://hub.docker.com/signup)

## Usage

### Step 1: Enter the vagrant environment

- The vagrant environment installs all prerequisites.

```bash
vagrant up && vagrant ssh
```

### Step 2: Navigate to ~/mofacts/mofacts/.deploy

- Using the following command, enter the deployment directory where the docker-compose file is located.

```bash
cd ~/mofacts/mofacts/.deploy
```

### Step 3: (Remote Storage for Docker Hub Only): Login to Docker Hub and Edit Docker-Compose

- Login to your docker hub account.

```bash
docker login
```

- Edit the docker-compose YAML file to reflect your docker hub username by changing the image tags for mofacts-mini and mofacts-syllables to specify your account name.

```docker
image: jrustyhaner/mofacts-syllables
```

to 

```docker
image: <your-docker-hub-username>/mofacts-syllables
```


### Step 4: Build or Run MoFaCTs using Docker

- The docker compose file will build MoFaCTs using meteor build automatically.
- Run the following command to build for remote:

```bash
docker-compose build
```

- Run the following command to start the server locally:
```bash
docker-compose run
```

### Step 5 (Remote Only): Upload to Docker Hub

```bash
docker-compose push
```

_Please see the remote install procedures on how to deploy your custom version of MoFaCTs. You will have to edit the docker-compose.yaml files to point to your docker hub account._



---

## 📚 See Also

- **[Installation Guide](Getting-Started-Installation)** - Choose the right installation type
- **[Local Install](Local-Install)** - Local development setup
- **[Remote Install](Remote-Install)** - Production server deployment
- **[Admin Reference](Admin-Reference)** - Administrative features
- **[GitHub Repository](https://github.com/memphis-iis/mofacts)** - Source code and issues
- **[FAQ](FAQ)** - Common questions and troubleshooting

---

**Need Help?** Check the [FAQ](FAQ) or report issues on [GitHub](https://github.com/memphis-iis/mofacts/issues).
