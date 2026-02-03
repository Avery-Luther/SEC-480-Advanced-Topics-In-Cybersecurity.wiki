dc1 is the domain controller for my network. This VM also has a sys-preped base snapshot. I was also required to use Powershell over ssh to configure Active Directory.

# Sys-Prep
I went through the standard Windows Server install. Instead of using Server Core, I used the full Desktop Experience because it will be useful later for clones of the sys-preped image.

Once I was prompted to enter the admin password, I hit CTRL+SHIFT+F3 to enter audit mode. I opened Powershell and ran `sconfig` to go fully manual for updates, change the timezone, and install all updates. Updating only took one reboot. After that I installed VMWare tools. This was done by right clicking the VM in ESXi, selecting guest OS then clicking install VMWare tools, then running the file on the virtual CD ROM. The last bit of sys-prep on the system was running each line of [this script](https://tinyurl.com/480sysprep) manually. While finishing the sys-prep script, the sysprep.exe command threw an error that said to check a log file. After reading the log file in C:\Windows\System32\Sysprep\Panther\setupact.log, I was quickly able to figure out that it needed to be restarted one last time before it could be fully syspreped. After that it ran great.

One last thing: to avoid any issues with MAC addresses, once the system was shutdown, I removed the network adapter then added it back to the system with an automatic MAC address. I also removed the CD drive. At this point the system is fully sys-preped and I took the base snapshot.

# VM Specific Configuration

## Network Configuration
Before I could install anything over SSH as I am required, I need to change the network and IP to the assigned 10.0.17.4 on the 480-wan network. I started by changing the network in the VM settings then turned on the VM to change the IP in the server manager.

## Active Directory Installation
From xubuntu-wan, I opened a terminal and SSHed into deployer@10.0.17.4. The next thing that I did was open `sconfig` and change the hostname to dc1 and the default gateway and DNS server to 10.0.17.2.
## DNS Configuration
## DHCP Setup