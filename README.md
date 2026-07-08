# Vagrant Installation and Configuration Lab Guide

## Project Information

| Item | Details |
|------|---------|
| *Project* | Vagrant Installation and Configuration Lab |
| *Course* | DevOps |
| *Student* | Adepomola Ayomide |
| *Documentation* | Markdown (.md) |

---

# Table of Contents

1. Introduction
2. Objectives
3. Prerequisites
4. Lab Environment
5. Step 1: Install Vagrant
6. Step 2: Verify the Installation
7. Step 3: Create a Project Directory
8. Step 4: Initialize the Vagrant Project
9. Step 5: Configure the Vagrantfile
10. Step 6: Start the Virtual Machine
11. Step 7: Stop and Destroy the Virtual Machine
12. Conclusion
13. Challenges Encountered
14. Lessons Learned
15. References

---

# Introduction

This lab demonstrates how to install, configure, and use Vagrant to create and manage virtual machines. It introduces the basic workflow of creating a Vagrant project, configuring a virtual machine, and interacting with it using common Vagrant commands. Completing this lab provides practical experience with virtualization and prepares students for more advanced DevOps tasks.

---

# Objectives

After completing this lab, students should be able to:

- Install Vagrant successfully.
- Verify the Vagrant installation.
- Create a Vagrant project.
- Configure a Vagrantfile.
- Start and access a virtual machine.
- Stop and destroy a virtual machine safely.

---

# Prerequisites

Before starting this lab, ensure the following software is installed:

- Git
- Git Bash
- Visual Studio Code
- Oracle VirtualBox
- Vagrant
- Internet connection

---

# Lab Environment

| Component | Version |
|-----------|----------|
| Operating System | Windows |
| Virtualization Provider | Oracle VirtualBox |
| Tool | Vagrant |
| Editor | Visual Studio Code 
---

# Step 1: Install Vagrant

## Purpose

The purpose of this step is to install Vagrant on the local machine. Vagrant is used to create and manage reproducible virtual development environments for DevOps projects.

## Procedure

1. Open a web browser.
2. Visit the official Vagrant Downloads page.
3. Select the version that matches your operating system.
4. Download the installer.
5. Run the installer and complete the installation by following the on-screen instructions.

## Download Link

https://developer.hashicorp.com/vagrant/downloads

## Expected Result

Vagrant should install successfully without errors. After installation, it becomes available from the command line.

## Screenshot

> Insert a screenshot of the Vagrant download page or the completed installation here.

Example:

markdown
![Vagrant Installation](images/vagrant-installation.png)


## Explanation

Installing Vagrant is the first requirement for creating and managing virtual machines. Once installed, it can work with virtualization providers such as Oracle VirtualBox to provision development environments automatically
## Screenshot

> Insert a screenshot of the Vagrant download page or the completed installation here.

Example:

```markdown
![Vagrant Installation]images/vagrant-installation.png
```
![Vagrant Installation](images/vagrant-installation.png)
---

# Step 2: Verify the Vagrant Installation

## Purpose

The purpose of this step is to confirm that Vagrant has been installed successfully and is available from the command line.

## Procedure

1. Open Command Prompt or Git Bash.
2. Run the following command:

```bash
vagrant --version
```


Alternatively, you can run:

```bash
vagrant
```


## Expected Result

The command should display the installed Vagrant version or a list of available Vagrant commands, confirming that the installation was successful.

## Screenshot

![Vagrant Version](images/vagrant-version.png)

## Explanation

Verifying the installation ensures that Vagrant is correctly installed and configured. If the command runs successfully, the system is ready to create and manage virtual machines using Vagrant.
---

# Step 3: Initialize the Vagrant Project

## Purpose

The purpose of this step is to initialize a new Vagrant project. This creates a Vagrantfile, which stores the configuration settings for the virtual machine.

## Command

```bash
vagrant init
```


## Expected Output

```text
A `Vagrantfile` has been placed in this directory.
You are now ready to `vagrant up` your first virtual environment!
```


## Screenshot

![Vagrant Init](images/vagrant-init.png)

## Explanation

The vagrant init command creates a default Vagrantfile in the project directory. This file defines how the virtual machine should be configured, including the operating system image (box), networking, shared folders, and provisioning settings. It serves as the foundation for managing the virtual machine using Vagrant.  
---

# Step 4: Configure the Vagrantfile

## Purpose

The purpose of this step is to configure the virtual machine by specifying the Vagrant box that will be used to create the VM.

## Configuration

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/bionic64"
end
```


> *Note:* The original lab guide used hashicorp/bionic64. With my mentor's approval, I used ubuntu/bionic64 because it is available and works correctly.

## Expected Output

The Vagrantfile is successfully updated and saved with the selected Ubuntu box configuration.

## Screenshot

![Vagrantfile Configuration](images/vagrant-installation.png)

## Explanation

The config.vm.box setting tells Vagrant which operating system image (box) to use when creating the virtual machine. In this lab, ubuntu/bionic64 was used successfully to create the Ubuntu 18.04 virtual machine.

---

# Step 5: Start the Virtual Machine

## Purpose

The purpose of this step is to create and start the virtual machine using the configuration stored in the Vagrantfile.

## Command

```bash
vagrant up
```


## Expected Output
```text
Machine booted and ready!
```
The virtual machine boots successfully, and Vagrant reports that the machine is ready.

## Screenshot

![Vagrant Up](images/vagrant-up.png)

## Explanation

The vagrant up command downloads the required box if necessary, creates the virtual machine, and starts it. This is the primary command used to launch a Vagrant environment.

---

# Step 6: Access the Virtual Machine

## Purpose

The purpose of this step is to connect to the running virtual machine using SSH.

## Command

```bash
vagrant ssh
```


## Expected Output

```text
Welcome to Ubuntu 18.04.6 LTS
vagrant@ubuntu:~$
```


## Screenshot

![Vagrant SSH](images/vagrant-ssh.png)

## Explanation

The vagrant ssh command opens a secure shell (SSH) session into the virtual machine, allowing you to execute Linux commands directly inside the Ubuntu environment.

---

# Step 7: Stop the Virtual Machine

## Purpose

The purpose of this step is to safely shut down the virtual machine when work is complete.

## Command

```bash
vagrant halt
```


## Expected Output

```text
Attempting graceful shutdown of VM...
```


## Screenshot

![Vagrant Halt](images/vagrant-halt.png)

## Explanation

The vagrant halt command gracefully powers off the virtual machine while preserving its state. The machine can later be restarted using vagrant up.   