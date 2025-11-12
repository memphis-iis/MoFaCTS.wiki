# Remote Install (Production Server)

**Last Updated:** 2025-01-12 | **For:** System Administrators | **Version:** Meteor 3.3.2+

> 💡 **New to installation?** Check the [Installation Guide](Getting-Started-Installation) to choose the right installation type.

---

## 📋 Overview

This guide covers deploying MoFaCTS to a **production server** for live student access. For local development, see the [Local Install guide](Local-Install).

MoFaCTS uses Docker containers for easy deployment. All deployment files are located here: https://github.com/memphis-iis/mofacts-docker

---

## MoFACTs-Mini and MoFaCTs-Full

MoFaCTS-Full is the comprehensive version of Dr. Phil Pavlik's MoFACTs system, which includes authoring tools utilizing Machine Learning. It requires additional containers from Dr. Andrew Olney's Docker Hub repositories. Due to its memory-intensive nature, it requires a minimum of 64GB RAM.

MoFaCTS-Mini is a more cost-effective version of the system that sacrifices authoring tools. It currently operates with around 3GB of RAM.

## Hardware Requirements

- 40GB of available storage space
- 3GB RAM (for MoFaCTS-Mini)
- 64GB RAM (for MoFaCTS-Full)

## Software Requirements (Remote)

- Linux Server running a modern distribution, such as Ubuntu
- Docker
- Docker Compose

## Deployment

To deploy MoFaCTs, follow the standard procedure for Docker Compose systems:

1. Create a folder named `/mofactsAssets` in the root directory. Store your `settings.json`, caches, and Symspell dictionaries in this folder. Edit `settings.json` to specify `/mofactsAssets` as the path and set the administrator user.
2. Navigate to the directory containing the desired `docker-compose.yaml` script. You may use the mini version, or the full version.
3. Run the following command: docker-compose up -d

## Testing

A Vagrantfile is provided in this repository along with a provisioning script that sets up all the requirements. To use it:

1. Run the following commands: vagrant up && vagrant ssh
2. Follow the instructions in the welcome message.
3. In your host browser, navigate to `localhost:3000`.
---

## 📚 See Also

- **[Installation Guide](Getting-Started-Installation)** - Choose the right installation type
- **[Local Install](Local-Install)** - Local development setup
- **[Building from Source](Building-Mofacts-using-Docker-Compose)** - Custom builds
- **[Admin Reference](Admin-Reference)** - Administrative features
- **[Cost Analysis](MoFaCTS-Implementation-Cost-analysis)** - Budget planning
- **[FAQ](FAQ)** - Common questions and troubleshooting

---

**Need Help?** Check the [FAQ](FAQ) or report issues on [GitHub](https://github.com/memphis-iis/mofacts/issues).
