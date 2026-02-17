PowerCLI is a Powershell library that allows for management of VMs in the VMware ecosystem. It uses almost identical syntax to the Hyper-V management tools it looked very familiar to me.

# Installation PowerCLI on Xubuntu
## Installing Powershell
To install Powershell on Xubuntu and other Ubuntu based distributions of Linux, run the following command.
```
sudo snap install powershell --classic
```

To enter Powershell run `pwsh`. 
 
## Installing PowerCLI and Initial Configuration
To install PowerCLI run

```
PS > Install-Module VMware.PowerCLI -Scope CurrentUser
PS > Get-Module VMware.PowerCLI -ListAvailable
```

Next, run the following commands to configure a few basic things for this environment.

``` 
# Because we will not be running a certificate authority in this environment, we are setting this to ignore 
PS > Set-PowerCLIConfiguration -InvalidCertificateAction Ignore
# This will opt your system out of spywa... I mean, anonymous user metrics
PS > Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false
# This last one wasnt in the lab doc, but the server I am running only has a spinning drive so any disk action takes ages.
# This sets the timeout from 5 minutes to infinite
PS > Set-PowerCLIConfiguration -WebOperationTimeoutSeconds -1
```

# Connecting to vCenter
Run the following command:

```
PS > Connect-VIServer -Server vcenter.avery.local
```

# Managing VMs  
## Basic Commands
### Get-VM
`Get-VM` gets VM objects. Use it in the shell to return a list of all VMs in your inventory. Use -Name or -Location to narrow down your search.
### Get-Snapshot
`Get-Snapshot` Will get snapshot objects given a VM object using the `-VM` flag.
## Extracting a VM From a Snapshot
