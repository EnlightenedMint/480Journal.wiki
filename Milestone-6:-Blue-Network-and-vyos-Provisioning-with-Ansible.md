Sources: https://vdc-download.vmware.com/vmwb-repository/dcr-public/73d6de02-05fd-47cb-8f73-99d1b33aea17/850c6b63-eb82-4d9c-bfcf-79279b5e5637/doc/New-VirtualSwitch.html
https://vdc-repo.vmware.com/vmwb-repository/dcr-public/6fb85470-f6ca-4341-858d-12ffd94d975e/4bee17f3-579b-474e-b51c-898e38cc0abb/doc/Get-NetworkAdapter.html
https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/select-object?view=powershell-7.3

Code:

```

>

function SwitchCreation([string] $SwitchName, [string] $PortName){
    try{

    New-VirtualSwitch -VMHost '192.168.7.27' -Name $SwitchName
    Get-VMHost '192.168.7.27' | Get-VirtualSwitch -Name $SwitchName | New-VirtualPortGroup -Name $PortName

    }
    catch{

        Write-Host "Error with creating Switch/Port"

    }


}

function Get-VMInfo([string] $VMName){
    
    $vm = Get-VM -Name $VMName
    $netAdapter = Get-NetworkAdapter -VM $vm | Select-Object -First 1
    $mac = $netAdapter.MacAddress
    $ip = (Get-VM | Where-Object {$_.name -eq $VMName}).Guest.IPAddress[0]
    $vmname = $vm.Name
    $result = @{

        VMName = $VMName
        IPAddr = $ip
        MacAddr = $mac

    }

    return New-Object PSObject -Property $result

}

```

Ansible Dependencies

sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version

cat >> ~/.ansible.cfg << EOF                                                               
[defaults]
host_key_checking = false
EOF


***

Ansible files: https://github.com/EnlightenedMint/480Journal/tree/main/ansible

Updated files: https://github.com/EnlightenedMint/480Journal/tree/main/Modules/480-Utils