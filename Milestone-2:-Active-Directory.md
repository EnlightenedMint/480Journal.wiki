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

