Ubuntu Server is Ubuntu, but for the server. In my environment I am utilizing Ubuntu server on a base VM for practice with Ansible. 

# Base VM creation
The VM was created with default settings for 64-bit Ubuntu with the only difference being the hard disk was thin-provisioned at 20GB instead of 25GB thick, and the network was set to VM Network. 

When installing the OS I made a new sudo user named `avery` and chose to install OpenSSH. After the installation I rebooted, removed the boot disk, logged in then ran the following commands to disable IPv6.

```
sudo sysctl -w net.ipv6.conf.all.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.default.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.lo.disable_ipv6=1
```

After that I ran [this script](https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-server.sh) to sys-prep the VM. This script will update the server, remove a lot of the things that should be unique like MAC addresses in configurations, and install VMWare tools. 

The final thing is to create a base snapshot in vcenter. 