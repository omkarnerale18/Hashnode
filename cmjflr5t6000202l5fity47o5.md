---
title: "How to Install Docker on Ubuntu?  (Official Docker Docs Guide)"
seoTitle: "How to Install Docker on Ubuntu (Official Docker Guide)"
seoDescription: "Learn how to install Docker on Ubuntu step by step using the official Docker documentation. This beginner-friendly guide covers prerequisites, installation,"
datePublished: Sun Dec 21 2025 10:46:46 GMT+0000 (Coordinated Universal Time)
cuid: cmjflr5t6000202l5fity47o5
slug: how-to-install-docker-on-ubuntu-official-docker-docs-guide
cover: https://cdn.hashnode.com/res/hashnode/image/upload/v1766313665334/ff84675e-ce20-4cf0-a9b5-9585fdda61e0.png
ogImage: https://cdn.hashnode.com/res/hashnode/image/upload/v1766313949105/93fb758e-0aef-47d3-bba5-3a0329e2e82d.png
tags: ubuntu, linux, docker, devops, containers, devops-articles

---

Docker is one of the most essential tools for DevOps engineers. Before working with containers, Kubernetes, CI/CD pipelines, or building microservices, you need Docker installed properly on your Linux system.

In this guide, we’ll follow the **official Docker documentation** for installing Docker Engine on Ubuntu step by step. You can also refer to official docker documentation → [https://docs.docker.com/engine/install/ubuntu/](https://docs.docker.com/engine/install/ubuntu/)

## **Note to Readers**

All the commands shared in this blog are taken directly from the **official Docker documentation** and are safe to use.  
You can confidently **copy and paste these commands** into your Ubuntu terminal to install Docker on your system.

Make sure you follow the steps in the same order and have sudo privileges.  
If any step fails, simply review the command or check the troubleshooting section below.

## **Why Use Docker from the Official Repository?**

Ubuntu comes with Docker packages in its own repositories, but those are often **outdated**. Installing from Docker’s official repository ensures you get the **latest stable release**, better support, and official updates.

## Prerequisites

Before installing Docker Engine on Ubuntu:

* You must be running a **64-bit Ubuntu version** (e.g., 24.04 LTS or 22.04 LTS).
    
* You need a user with **sudo privileges**.
    
* If you have older Docker versions or conflicting packages, uninstall them.
    

To remove old or conflicting packages:

```bash
sudo apt remove docker.io docker-compose docker-compose-v2 docker-doc
sudo apt remove containerd runc
```

This ensures no conflicts with the official Docker Engine packages.

STEP 1 —&gt; **Update Ubuntu System**

Start by updating your local package index:

```bash
sudo apt update
```

It’s a good practice to upgrade installed packages:

```bash
sudo apt upgrade -y
```

This ensures a clean environment for Docker.

STEP 2 —&gt; Install Required Packages

Install packages that allow APT to work with HTTPS repositories:

```bash
sudo apt install -y ca-certificates curl gnupg lsb-release
```

These packages are prerequisites for adding Docker’s official repository.

STEP 3 —&gt; Add Docker’s Official GPG Key

Docker signs its packages with a GPG key to ensure they aren’t tampered with.

Create the keyrings directory:

```bash
sudo mkdir -p /etc/apt/keyrings
```

Download and store the official Docker GPG key:

```bash
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
     -o /etc/apt/keyrings/docker.gpg
```

Give read permission so APT can use it:

```bash
sudo chmod a+r /etc/apt/keyrings/docker.gpg
```

This step verifies the authenticity of Docker packages.

STEP 4 —&gt; Add Docker Repository

Add Docker’s repository as a source for installing Docker Engine:

```bash
echo \
"deb [arch=$(dpkg --print-architecture) \
    signed-by=/etc/apt/keyrings/docker.gpg] \
    https://download.docker.com/linux/ubuntu \
    $(lsb_release -cs) stable" | \
sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Then update the package index again:

```bash
sudo apt update
```

This sets up your system to download the latest Docker packages directly from Docker.

STEP 5 —&gt; Install Docker Engine

Now install Docker Engine and related components:

```bash
sudo apt install -y docker-ce docker-ce-cli containerd.io \
                    docker-buildx-plugin docker-compose-plugin
```

This installs:

✔ Docker Engine  
✔ CLI tools  
✔ Container runtime  
✔ Buildx and Compose plugin support

Docker Engine will automatically **start after installation**.

STEP 6 —&gt; Verify Docker is Running

Check the Docker service status:

```bash
sudo systemctl status docker
```

You should see:

```bash
active (running)
```

This confirms Docker is installed and running.

STEP 7 —&gt; Test Docker Installation

Docker provides a test container called **hello-world**.

Run it with:

```bash
sudo docker run hello-world
```

If everything is set up correctly, this command:

✔ Downloads the image  
✔ Starts a container  
✔ Prints a confirmation message

This proves Docker Engine is working on your Ubuntu machine.

## **Optional — Run Docker Without sudo**

By default, Docker commands require `sudo`. To avoid that:

1. Add your user to the `docker` group:
    

```bash
sudo usermod -aG docker $USER
```

2. Apply changes:
    

```bash
newgrp docker
```

Or simply log out and log back in.

This allows running Docker without root privileges.

## **Troubleshooting Tips**

### ❌ Permission Denied

If you get errors like:

```bash
permission denied while trying to connect to the Docker daemon
```

Solution: add your user to the Docker group (as shown above).

### ❌ Docker Service Not Running

If Docker isn’t running:

```bash
sudo systemctl start docker
sudo systemctl enable docker
```

Then check status again.

## Conclusion

Installing Docker on Ubuntu from the **official Docker Engine repository** ensures you get the latest, most secure, and fully supported version.