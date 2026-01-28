Xubuntu-wan is a VM that runs Xubuntu Linux that is for managing things on my internal "WAN" network. This is also the VM that I provisioned to have the master base image as for other Xubuntu VM's as a snapshot. 

# Initial Setup

## Provisioning For Base Image

### Initial Virtual Machine Settings
* 2 CPU's
* 4 GB of RAM
* 32 GB of storage 
* Network: VM Network (For access to the internet on first boot) 
* Disk drive image: Xubuntu 25.04 Desktop AMD64

### Installation

I updated in the installation process as opposed to after. I also opted for Xubuntu Minimal to speed up the installation. Once installed, I ran the script provided at [this link](https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-desktop.sh). I made a few modifications to omit installing Chrome or Chrome Remote desktop because I don't like those products. Instead, I installed Firefox. I then shut down the system and took the base snapshot.

## Xubuntu-wan Setup

After I took the snapshot, I swapped the system over to the 480-wan network and turned it on. I then added a new named user `avery` and added myself to the sudo group. I logged out, then deleted champuser. After that I assigned the system the ip 10.0.17.100 and pointed it to 10.0.17.2 for both the default gateway and DNS. I used this Netplan configuration:<br>
<img width="434" height="241" alt="{DD2E646E-DF87-4E04-BEE3-A08F2E7D7B26}" src="https://github.com/user-attachments/assets/c2c96794-1fb7-4845-bb87-b9e79aef514f" />

At this point the system is ready for use. 