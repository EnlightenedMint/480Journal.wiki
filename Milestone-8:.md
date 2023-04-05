Use your 480-Utils Script to deploy the Linux Server of your choice, The example uses a rocky and ubuntu virtual machine from Milestone 7.
Add an Edit-Vm function to your 480-Utils that allows you to modify the memory and cpu count for a given VM.  SIEMs typically require more than the default
Function for editing VM specs at bottom: https://github.com/EnlightenedMint/480Journal/blob/main/Modules/480-Utils/480-Utils.psm1

```
function EditVM([string] $vmname){
    Write-Host "Current VM memory in GB is:" $(Get-VM -Name $vmname).MemoryGB
    Write-Host "Current VM CPU core count is:" $(Get-VM -Name $vmname).CoresPerSocket
    $vm = Get-VM -Name "$vmname"
    $memUpgrade = Read-Host "Do you want to change the memory of the VM (y/n)?"
        if ($memUpgrade -eq "y"){
            $memGB = Read-Host "Enter new memory size in GB"
            Set-VM -VM $vm -MemoryGB $memGB
        }
    $cpuUpgrade = Read-Host "Do you want to change the cpu core count of the VM (y/n)?"
        if ($cpuUpgrade -eq "y"){
            $cpucore = Read-Host "Enter the new core count"
            Set-VM -VM $vm -CoresPerSocket $cpucore
        }
    Write-Host "Pronto." -ForegroundColor "yellow"
}
```
Installed Wazuh server and client on Ubuntu VMs made in previous lab.
Link to playbook and inventory file:
https://github.com/EnlightenedMint/480Journal/tree/main/ansible
https://github.com/EnlightenedMint/480Journal/tree/main/ansible/inventories