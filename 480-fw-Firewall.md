480-fw is a VyOS firewall that straddles the 480-WAN and the real Freeman WAN network.

# Installing VyOS 

On the first boot, I was be prompted to login. The default credentials are username "vyos" and password "vyos". Vyos will not automatically drop you into the installation process so to start that run `install image`. I used the default options unless I needed to confirm partitioning or other irreversible changes in which case I responded yes. Once I was done, I rebooted the system. 

# Initial Setup 

The first thing that I had to do is to get rid of layer 2 interface addresses from the configuration. This can cause problems because if you create a clone of the VM, those layer 2 addresses are still going to be the same in the configuration as the original but on the "hardware" side they will be different. To see the interface settings I went into configuration mode by running `conf` (VyOS is like Cisco IOS where you can enter the shortest unique command and have it register) then ran `show interfaces`. To delete those hardware interfaces I ran `delete interface ethernet INTERFACE hw-id` where INTERFACE is the interface number like `eth0`. I did this for each interface. When I was done I ran `commit` then `save`. 

Next, just so that there is an IP address on boot, I enabled DHCP on eth0 by running `set interfaces ethernet eth0 address dhcp` 

I then set SSH to listen on 0.0.0.0 by running `set service ssh listen-address 0.0.0.0`. All of these changes allow for automation over SSH with a fresh clone later down the line. At this point I saved my configuration (`commit` `save`) and shutdown the system. From here I created the base snapshot in ESXi.

On the next boot, I changed the password by entering the configuration menu 