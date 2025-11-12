# Local Install (Development)

**Last Updated:** 2025-01-12 | **For:** Developers & Local Testing | **Version:** Meteor 3.3.2+

> 💡 **New to installation?** Check the [Installation Guide](Getting-Started-Installation) to choose the right installation type.

---

## 📋 Overview

This guide covers installing MoFaCTS on your local machine for **development** and **testing** purposes. For production server deployment, see the [Remote Install guide](Remote-Install).

**Deployment files:** https://github.com/memphis-iis/mofacts-docker

**Main repository:** https://github.com/memphis-iis/mofacts

**Full README:** https://github.com/memphis-iis/mofacts#readme

---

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

## Detailed Local Usage Guide

1. **Use Git to pull https://github.com/memphis-iis/mofacts-docker into your preferred directory.**

    Prerequisite: You should have Git installed on your computer. If not, you can download it from the official Git website (https://git-scm.com/downloads). 

    Details: Git is a free and open source distributed version control system designed to handle everything from small to very large projects with speed and efficiency. It's used for versioning and collaborative development.

    Steps: Open Terminal (on MacOS or Linux) or Git Bash (on Windows) and navigate to the directory where you want to clone the repository. You can change the directory by using the `cd` (change directory) command followed by the path of the directory. Once you're in the desired directory, run the following command:

    ```
    git clone https://github.com/memphis-iis/mofacts-docker.git
    ```

    This command will create a new directory in your current location with the name `mofacts-docker`, which contains the files from the repository.

2. **Edit the /mofactsAssets/settings.json to setup the admin user account.**

    Details: The `settings.json` file is a configuration file that allows you to manage various settings of the application. Here, you need to set up the admin user account.

    Steps: Navigate to the `mofactsAssets` directory, which should now be in the `mofacts-docker` directory you cloned earlier. Open the `settings.json` file in a text editor of your choice (like Notepad, Atom, or VS Code). Find the section for the admin user account, and modify the fields as necessary. Save and close the file when you're done.

3. **Navigate a PowerShell or Terminal Prompt to that directory.**

    Details: PowerShell is a task automation and configuration management framework from Microsoft, consisting of a command-line shell and scripting language. On MacOS or Linux, you can use Terminal.

    Steps: Open PowerShell (on Windows) or Terminal (on MacOS or Linux) and navigate to the directory where you cloned the repository using the `cd` command followed by the directory path.

    ```
    cd path_to_your_directory/mofacts-docker
    ```

    Replace `path_to_your_directory` with the actual path where the `mofacts-docker` directory is located.

4. **Run the following commands: `vagrant up && vagrant ssh`**

    Prerequisite: You need to have Vagrant and VirtualBox (or another provider supported by Vagrant) installed on your computer. Vagrant is a tool for building and managing virtual machine environments in a single workflow. If not already installed, you can download them from the official Vagrant (https://www.vagrantup.com/downloads) and VirtualBox (https://www.virtualbox.org/wiki/Downloads) websites.

    Details: Running `vagrant up` command will turn on the virtual machine (VM) defined by the Vagrantfile in the current directory. It also provisions the VM if the provisioning script is provided. After the VM is running, `vagrant ssh` command allows you to securely log into the VM and interact with it.

    Gotcha: Ensure that the versions of Vagrant and VirtualBox are compatible with each other. Compatibility issues might lead to errors during the setup process.

5. **Follow the instructions in the welcome message.**

    Details: After you've successfully logged into the virtual machine, you should see a welcome message that might contain further instructions or information about the virtual machine. Make sure to read it thoroughly and follow any additional instructions that might be relevant to your setup.

6. **In your host browser, navigate to localhost:3000.**

    Details: You can access the application through your web browser by going to `localhost:3000`. This is because the application is set up to run on port 3000 in the virtual machine, and the port is forwarded to your host machine.

    Gotcha: If you are running other applications that also use port 3000, you may encounter a conflict. You'll need to either stop the other applications or change the port in the Vagrantfile for the virtual machine.
---

## 📚 See Also

- **[Installation Guide](Getting-Started-Installation)** - Choose the right installation type
- **[Remote Install](Remote-Install)** - Production server deployment
- **[Building from Source](Building-Mofacts-using-Docker-Compose)** - Custom builds
- **[Admin Reference](Admin-Reference)** - Administrative features
- **[Quick Start: Content Creation](Quick-Start-Content-Creation)** - Create your first lesson
- **[FAQ](FAQ)** - Common questions and troubleshooting

---

**Need Help?** Check the [FAQ](FAQ) or report issues on [GitHub](https://github.com/memphis-iis/mofacts/issues).
