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
This is the code that I mostly copied from [Green Mountain Cyber](https://greenmountaincyber.com/docs/topics/vmware/powercli/extracting-snapshots/), but because I was running it against a few different VMs and had a few snapshots that were called `base` and some that were called capital `B` `Base`, I added a few prompts with Get-VM and Get-Snapshot just to make sure that I got the names right without having to edit the script or flick to vcenter.

```
$vserver="vcenter.avery.local"
Connect-VIServer($vserver)

Write-Host "Existing VMs:"
Get-VM -Location "480-avery" | Select Name
$basevmname = Read-Host -Prompt "Which VM would you like to extract from?"
$vm=Get-VM -Name $basevmname

Write-Host "Snapshots:"
Get-Snapshot -VM $vm | Select Name
$basesnapshotname = Read-Host -Prompt "Which snapshot do you want to extract?"
$newvmname = Read-Host -Prompt "New VM name" 


$snapshot=Get-Snapshot -VM $vm -Name $basesnapshotname
$vmhost=Get-VMHost -Name "super26.avery.local"
$ds=Get-DataStore -Name datastore1
$linkedname = "{0}.linked" -f $vm.name 

$linkedvm = New-VM -LinkedClone -Name $linkedname -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds
$newvm = New-VM -Name $newvmname -VM $linkedvm -VMHost $vmhost -Datastore $ds

$newvm | new-snapshot -Name "Base"

$linkedvm | Remove-VM
```

Essentially what this code does is get the VM object, then from there gets the snapshot, host, and datastore objects from it, creates a linked clone of the original vm from that snapshot. It then clones that linked clone into a full clone that becomes that final VM. It finally takes a base snapshot, then deletes the linked clone.

## Creating Linked Clones
This script is much like the one to extract base VMs except it does not delete the linked clone and doesn't make a full clone of the linked clone.

```
$vserver="vcenter.avery.local"
Connect-VIServer($vserver)

Write-Host "Existing VMs:"
Get-VM -Location "480-avery" | Select Name
$basevmname = Read-Host -Prompt "Which VM would you like to clone from?"
$vm=Get-VM -Name $basevmname
Get-Snapshot -VM $vm | Select Name
$snapshot = Read-Host -Prompt "Which snapshot would you like to use for reference?"
$newvmname = Read-Host -Prompt "New VM name" 



$vmhost=Get-VMHost -Name "super26.avery.local"
$ds=Get-DataStore -Name datastore1


$linkedvm = New-VM -LinkedClone -Name $newvmname -VM $vm -VMHost $vmhost -Datastore $ds -ReferenceSnapshot $snapshot


$linkedvm
```