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