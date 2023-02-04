Install Windows 2019 with similar settings to other VMs.

Enter the Windows install (choose the GUI version) and continue until the administrator account password prompt. Hit CTRL+SHIFT+F3 to enter audit mode when you reach the admin account password prompt. 

----
Use Sconfig in powershell:

Change update settings to manual

Set date and time

Download and install updates (select all)

----
Install VMWare Tools: 

Right click the VM in the dashboard and hover over Guest OS and then select Install VMWare Tools.

Enter the File explorer and run Setup64

Use the default settings and reboot when asked

----

Install the script that is posted with the lab.

Powershell and type wget <link> -OutFile windows-prep.ps1

Edit the file:

![image](https://user-images.githubusercontent.com/70814400/216103576-65fa02de-8ce4-4f7a-93ec-784f3b7ac6d3.png)

Unblock-File .\windows-prep.ps1

Set-ExecutionPolicy RemoteSigned

.\windows-prep.ps1

Reboot VM when finished running script

Open file in editor once more and copy the XML line and paste into PShell

Remove ROM and take a snapshot like previous installations


***

Networking:

Swap to the 480 network and change network settings according to spreadsheet. Local server -> Ethernet 0 -> Properties -> IPV4 -> Properties

![image](https://user-images.githubusercontent.com/70814400/216667396-2cfcbbcb-3973-4f83-a041-b22f10641993.png)

In the Local server tab, change the hostname.

Adding ADDS, DNS, RDP, and DHCP via Terminal on XUbuntu:

ADDS:

`Install-WindowsFeature -name AD-Domain-Services -IncludeManagementTools` - Add ADDS

`Install-ADDSForest -DomainName bryan.local -InstallDNS` - Forest and install DNS

`New-ADUser -Name "USERNAMEADM" -Accountpassword (Read-Host -AsSecureString "AccountPassword") -Enabled $true` - Create user and enable

`Add-ADGroupMember -Identity "Domain Admins" -Members USERNAMEADM` - Set as Admin

DNS: 

`Add-DnsServerResourceRecordA -Name "host23" -ZoneName "contoso.com" -AllowUpdateAny -IPv4Address "172.18.99.23"` This example adds a type A DNS record for a host named host23 in the zone named contoso.com. The command specifies AllowUpdateAny

`Add-DnsServerResourceRecordPtr -Name "17" -ZoneName "0.168.192.in-addr.arpa" -AllowUpdateAny -PtrDomainName "host17.contoso.com"` This command adds a type PTR DNS record in the zone named contoso.com. The record maps IP address 192.168.0.17 to the name host17.contoso.com. The command includes the AllowUpdateAny parameter

RDP: 

`Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0`

`Enable-NetFirewallRule -DisplayGroup "Remote Desktop"`

DHCP:

`Install-WindowsFeature DHCP -IncludeManagementTools` -  install DHCP

`netsh dhcp add securitygroups` - the DHCP Administrators and DHCP Users security groups are created in Local Users and Groups on the DHCP server.

`Restart-Service dhcpserver` - restarts the DHCP service on the local computer

`Add-DHCPServerv4Scope -Name “Name of Scope” -StartRange 10.0.17.101-EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active` - Adds a scope with the specified parameters

`Set-DhcpServerv4Scope -ScopeId 10.0.17.0-LeaseDuration 60.00:00:00` - Sets lease duration to 60 days

`Set-DHCPServerv4OptionValue -ScopeID 10.0.17.0 -DnsDomain bryan.local -DnsServer 10.0.17.4 -Router 10.0.17.2` - Authorizes DHCP to work in domain

Restart DHCP and check scope and DHCP in DC with:

`Get-DhcpServerv4Scope`

`Get-DhcpServerInDC'