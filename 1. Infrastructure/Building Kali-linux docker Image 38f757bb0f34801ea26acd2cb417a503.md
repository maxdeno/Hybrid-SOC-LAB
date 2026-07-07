# Building Kali-linux docker Image

My laptop has limited resources, i.e 8gb ram and 256gb SSD. To work with these restrictions, I have partitioned my ssd in two ways.
    1. My primary OS takes about 150 GB --- Ubuntu OS.
    2. My VM and docker image share the 100 GB --- Windows Vm and Kali linux docker image.

I have installed my windows VM using virtualbox because it easy and effeicient.

For my Kali linux machine, I have relied on containerization. This is because containerization strips of the virtualization overhead. It consumes memory required by active command-line tools, leaving a lot of space for my host system and windows vm.

**Kali Docker Configuration**

This guide provides the step-by-step process of pulling, configuring and deploying a headless Kali Linux Docker container.

#### Prerequisites

- A ubuntu host machine
- Docker Engine Installed via the terminal for memory effeciency.
- A dedicated directory or partition for persistent storage.

1. **Create a persistent Data volume**

Docker container are notorious for destroying any files generated when the container stops. To ensure my files were safe and could be used again. I mapped a local directory to the container.

```bash
mkdir -p /run/media/d3m4x/16bc1d0d-0438-47e3-9eae-64388176a942/kali_data
```

1. **Pull the official Kali Rolling Image**

The Kali-rolling tag ensures the downloaded docker image is most up-to-date. 

The official kali Linux Docker image is maintained by Offensive security.

```bash
docker pull kalilinux/kali-rolling
```

I had installed docker earlier on my base system.

1. **Deploy the container with Network privileges**

To ensure the machine functioned as an effective attacking machine, I set the container to communicate with other machines on my local host and execute raw network packets.

I run this command while launching the container.

```bash
sudo docker run -it --name kali_attacker   --network host   --cap-add=NET_ADMIN   -v /run/media/d3m4x/16bc1d0d-0438-47e3-9eae-64388176a942/kali_data:/root   kalilinux/kali-rolling /bin/bash

```

The deployment flags:

> 
> 
> - **`-name kali_attacker`**: Assigns a recognizable name to the container for easy management.
> - **`-network host`**: Bypasses Docker’s isolated NAT, allowing the container to share the host's network stack directly. This is crucial for scanning local VirtualBox or VMware targets.
> - **`-cap-add=NET_ADMIN`**: Grants the container elevated privileges to manipulate network interfaces, a requirement for advanced packet-crafting tools.
> - **`v [local_path]:/root`**: Mounts your persistent storage directory directly into the root folder of the Kali container.

1. **Offensive Toolset installation.**

The kali-linux docker image has no tools. I installed core security tools manually.

Steps followed:

1. Update the package repository.
    
    ```bash
    apt update
    ```
    
2. Install headless metapackage. This installs the standard suite of command-line security tools without the graphical environment.
    
    ```bash
    apt install -y kali-linux-headless
    ```
    

1. Managing the container.
    
    To pause my session, I type `exit.` All file remain safe on my local storage directory.
    
    To restart the container, I run: 
    
    ```bash
    docker start -ai kali_attacker
    ```
    

**Conclusion**

By using the docker engine, I have deployed a fully functional Kali Linux environment that consumes a less hardware resources.

![Kali Image.png](Building%20Kali-linux%20docker%20Image/Kali_Image.png)