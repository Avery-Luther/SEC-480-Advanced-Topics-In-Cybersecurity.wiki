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
```
avery@xubuntu-wan:~$ ssh deployer@10.0.17.4
PS C:\Users\deployer> Get-WindowsFeature -Name AD* # Sanity check to make sure I remembered the full name for the ADDS feature
PS C:\Users\deployer> Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools # Installs ADDS. Make sure the output says success true
PS C:\Users\deployer> Import-Module ADDSDeployment # Importing the modules for installing a new domain
PS C:\Users\deployer> Install-ADDSForest -DomainName "avery.local" -InstallDNS # Installing the new forest. system reboots
avery@xubuntu-wan:~$ ssh deployer@10.0.17.4
PS C:\Users\deployer> New-ADUser -name "avery-adm" -AccountPassword (ConvertTo-SecureString "Im not telling you my password" -AsPlainText -Force) -Enabled $true # Creating an ADM user
PS C:\Users\deployer> Add-ADGroupMember -Identity "Domain Admins" -Members "avery-adm" # elevating its privileges to Domain Admin
PS C:\Users\deployer> Add-ADGroupMember -Identity "Enterprise Admins" -Members "avery-adm" # elevating its privileges to Enterprise Admin
PS C:\Users\deployer> exit
avery@xubuntu-wan:~$ ssh avery-adm@10.0.17.4
PS C:\Users\avery-adm> New-NetFirewallRule -DisplayName "Allow DNS TCP" -LocalPort 53 -Protocol TCP -Action allow # Opening ports for ADDS
PS C:\Users\avery-adm> New-NetFirewallRule -DisplayName "Allow DNS UDP" -LocalPort 53 -Protocol UDP -Action allow
PS C:\Users\avery-adm> New-NetFirewallRule -DisplayName "Allow Kerberos TCP" -LocalPort 88 -Protocol TCP -Action allow
PS C:\Users\avery-adm> New-NetFirewallRule -DisplayName "Allow Kerberos UDP" -LocalPort 88 -Protocol UDP -Action allow
PS C:\Users\avery-adm> New-NetFirewallRule -DisplayName "Allow LDAP TCP" -LocalPort 389 -Protocol TCP -Action allow
PS C:\Users\avery-adm> New-NetFirewallRule -DisplayName "Allow LDAP UDP" -LocalPort 389 -Protocol UDP -Action allow
```
## DNS Configuration
```
PS C:\Users\avery-adm> Add-DnsServerPrimaryZone -NetworkID "10.0.17.0/24" -ReplicationScope Forest # Creating the reverse lookup zone 
PS C:\Users\avery-adm> Add-DnsServerResourceRecordA -Name "480-fw" -ZoneName "avery.local" -CreatePtr -IPv4Address "10.0.17.2" # Adding A records
PS C:\Users\avery-adm> Add-DnsServerResourceRecordA -Name "xubuntu-wan" -ZoneName "avery.local" -CreatePtr -IPv4Address "10.0.17.100"
PS C:\Users\avery-adm> Add-DnsServerResourceRecordA -Name "vcenter" -ZoneName "avery.local" -CreatePtr -IPv4Address "10.0.17.3"
```
## DHCP Setup
```
PS C:\Users\avery-adm> Install-WindowsFeature -Name DHCP -IncludeManagementTools # Installing the DHCP server
PS C:\Users\avery-adm> Add-DhcpServerInDC -DnsName "dc1.avery.local" -IPAddress "10.0.17.4"
PS C:\Users\avery-adm> Add-DhcpServerV4Scope -Name "wan" -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active # Setup the scope
PS C:\Users\avery-adm> Set-DhcpServerV4OptionValue -ScopeId 10.0.17.0 -DnsServer 10.0.17.4 -Router 10.0.17.2
PS C:\Users\avery-adm> 
```
## RDP
```
PS C:\Users\avery-adm> Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server\' -Name "fDenyTSConnections" -Value 0 #Enable RDP
PS C:\Users\avery-adm> Enable-NetFirewallRule -DisplayGroup "Remote Desktop" # Open RDP ports on the firewall
```