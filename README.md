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