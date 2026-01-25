480-fw is a VyOS firewall that straddles the 480-WAN and the real Freeman WAN network.

# Installing VyOS 

On the first boot, I was be prompted to login. The default credentials are username "vyos" and password "vyos". Vyos will not automatically drop you into the installation process so to start that run `install image`. I used the default options unless I needed to confirm partitioning or other irreversible changes in which case I responded yes. Once I was done, I rebooted the system. 

# Initial Setup 
## Creating the Base Image
The first thing that I had to do is to get rid of layer 2 interface addresses from the configuration. This can cause problems because if you create a clone of the VM, those layer 2 addresses are still going to be the same in the configuration as the original but on the "hardware" side they will be different. To see the interface settings I went into configuration mode by running `conf` (VyOS is like Cisco IOS where you can enter the shortest unique command and have it register) then ran `show interfaces`. To delete those hardware interfaces I ran `delete interface ethernet INTERFACE hw-id` where INTERFACE is the interface number like `eth0`. I did this for each interface. When I was done I ran `commit` then `save`. 

Next, just so that there is an IP address on boot, I enabled DHCP on eth0 by running `set interfaces ethernet eth0 address dhcp` 

I then set SSH to listen on 0.0.0.0 by running `set service ssh listen-address 0.0.0.0`. All of these changes allow for automation over SSH with a fresh clone later down the line. At this point I saved my configuration (`commit` `save`) and shutdown the system. From here I created the base snapshot in ESXi.

On the next boot, I changed the password by entering the configuration menu and running the command `set system login user vyos authentication plaintext-password INSERTPASSWORDHERE`. Of course my password is not INSERTPASSWORDHERE but that is where the password would go in plaintext. This change is not in the image but should be done after every subsequent clone of the base image.

## Assigning IP Addresses and Basic Network Configuration

Like any other firewall or system with multiple interfaces, I started by checking that my interfaces matched up with the hardware. This is done by checking the MAC addresses in both ESXi (advanced adapter settings) and on the guest OS (`show interface`). After this, I entered the addresses to the corresponding interfaces with `set interface ethernet eth0 address 10.0.17.2/24`. 

The next thing I did was set the default route for all out going packets. This will ensure that traffic destined for the Internet will get there. I did this by running `set protocols static route 0.0.0.0/0 next-hop 192.168.3.250`. 

Then for DNS, I set the correct addresses by running `set system name-server 192.168.4.4` and the same for 192.168.4.5. I also wanted DNS forwarding for any systems on my network so I ran `set service dns forwarding listen-address 10.0.17.2`, `set service dns forwarding allow from 10.0.17.0/24`, and `set service dns forwarding system`.

After that, I set up NAT for the 10.0.17.0 network. This was done by running `set nat source rule 10 source address 10.0.17.0/24`, `set nat source rule 10 outbound-interface eth0`, and `set nat source rule 10 translation address masquerade`. 

The last thing that needed to get done was changing the hostname. To do that I ran `set system host-name 480-fw-26`.