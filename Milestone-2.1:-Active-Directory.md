In this lab, I created a new VM that runs Windows Server 2019 that will act as my domain controller. It also has a sys-preped base snapshot for creating clones later. 

# Deliverables
## Demo Video
[Link to the Demo Video](https://drive.google.com/file/d/1pH9980Mu7tDWHqEeOKHnRIYzp2sLMYqR/view?usp=drive_link) (Only available to Champlain faculty)
## Every command used to configure DC1 over SSH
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
PS C:\Users\avery-adm> Add-DnsServerPrimaryZone -NetworkID "10.0.17.0/24" -ReplicationScope Forest # Creating the reverse lookup zone 
PS C:\Users\avery-adm> Add-DnsServerResourceRecordA -Name "480-fw" -ZoneName "avery.local" -CreatePtr -IPv4Address "10.0.17.2" # Adding A records
PS C:\Users\avery-adm> Add-DnsServerResourceRecordA -Name "xubuntu-wan" -ZoneName "avery.local" -CreatePtr -IPv4Address "10.0.17.100"
PS C:\Users\avery-adm> Add-DnsServerResourceRecordA -Name "vcenter" -ZoneName "avery.local" -CreatePtr -IPv4Address "10.0.17.3"
PS C:\Users\avery-adm> Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server\' -Name "fDenyTSConnections" -Value 0 #Enable RDP
PS C:\Users\avery-adm> Enable-NetFirewallRule -DisplayGroup "Remote Desktop" # Open RDP ports on the firewall
PS C:\Users\avery-adm> Install-WindowsFeature -Name DHCP -IncludeManagementTools # Installing the DHCP server
PS C:\Users\avery-adm> Add-DhcpServerInDC -DnsName "dc1.avery.local" -IPAddress "10.0.17.4"
PS C:\Users\avery-adm> Add-DhcpServerV4Scope -Name "wan" -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active # Setup the scope
PS C:\Users\avery-adm> Set-DhcpServerV4OptionValue -ScopeId 10.0.17.0 -DnsServer 10.0.17.4 -Router 10.0.17.2
PS C:\Users\avery-adm> 
```
# Relevant pages
* [[dc1 Domain Controller]]
# Outside Sources
* [Installation of AD over Powershell](https://medium.com/@serkanturan_79203/installing-active-directory-with-powershell-ea48de56088c)