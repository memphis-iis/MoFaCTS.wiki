Follow [ReadMe](https://github.com/memphis-iis/mofacts-ies#mofacts-readme)

# Local Install

These instructions refer to another repository for this setup. The files mentioned are located here: https://github.com/memphis-iis/mofacts-docker

MoFaCTS-Full is the comprehensive version of Dr. Phil Pavlik's MoFACTs system, which includes authoring tools utilizing Machine Learning. It requires additional containers from Dr. Andrew Olney's Docker Hub repositories. Due to its memory-intensive nature, it requires a minimum of 64GB RAM.

MoFaCTS-Mini is a more cost-effective version of the system that sacrifices authoring tools. It currently operates with around 3GB of RAM.


## Software Requirements (Local)

- Windows 10, Linux, or Mac OSX
- Vagrant
- Virtualbox
- Git

## Local Usage

A Vagrantfile is provided in this repository along with a provisioning script that sets up all the requirements. To use it:

1. Use Git to pull https://github.com/memphis-iis/mofacts-docker into your preferred directory.
2. Edit the /mofactsAssets/settings.json to setup the admin user account.
3. Naviagte a PowerShell or Terminal Prompt to that directory
4. Run the following commands: vagrant up && vagrant ssh
5. Follow the instructions in the welcome message.
6. In your host browser, navigate to `localhost:3000`.