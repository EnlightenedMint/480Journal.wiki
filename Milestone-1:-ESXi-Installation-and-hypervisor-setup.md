To begin setup:
Remote Control -> IKVM5 -> open console

![image](https://user-images.githubusercontent.com/70814400/214143205-e4a69690-b436-4fe2-b3c7-b6be84f110f0.png)

System was powered on and boot menu was accessed by pressing F11

Afterwards, ESXi was installed using the provided thumb drive and network settings were set according to the network assignment spreadsheet. The root password was also set. **Note that hostname may need to be changed if system was not previously used**

![image](https://user-images.githubusercontent.com/70814400/214144747-62ce007e-2e10-4f4a-aadc-3f2e871fb92d.png)

![image](https://user-images.githubusercontent.com/70814400/214144773-54773bce-f418-453c-bc03-adab19c768dd.png)

![image](https://user-images.githubusercontent.com/70814400/214144869-8c61a37b-18e2-46ae-a9e6-756e02f9e732.png)

![image](https://user-images.githubusercontent.com/70814400/214144922-afb8aaca-e695-4a4e-97de-cd8e14041e7b.png)


***

ISOs and Networking

A new datastore was created named datastore2-NAMEOFSYSTEM:

![image](https://user-images.githubusercontent.com/70814400/214146390-82fcb676-85e8-447b-9237-35159d5b04b1.png)

![image](https://user-images.githubusercontent.com/70814400/214146480-a88f2233-c1ce-4331-ad22-74db674f036f.png)

No settings were changed minus the name change

In the datastore browser a new directory was created on the newly created datastore: 
![image](https://user-images.githubusercontent.com/70814400/214146708-7fe4aa04-7563-415f-875a-92f245d750ae.png)

ISOs were then pulled into the directory via SSH.

Host -> Actions -> Services -> Enable SSH

![image](https://user-images.githubusercontent.com/70814400/214146978-68a98f96-0f69-4238-8db6-a0839eebcab3.png)

![image](https://user-images.githubusercontent.com/70814400/214147201-4a3c2d47-b741-4f9b-a43a-f544286b63ce.png)

![image](https://user-images.githubusercontent.com/70814400/214147446-cb9df7e5-72de-43eb-b008-e45160153d05.png)

![image](https://user-images.githubusercontent.com/70814400/214147593-cd085011-9a27-4eb7-be8a-658c80910ce7.png)

Xubuntu, VCSA, and vyOS were pulled

Adding a new switch:

![image](https://user-images.githubusercontent.com/70814400/214187826-be309a02-e297-4805-9c42-f01694f5c5d9.png)
![image](https://user-images.githubusercontent.com/70814400/214187977-630dbeb6-69b4-4fb0-9f82-e0fa3578124a.png)

Remove uplink

Adding a port group:

![image](https://user-images.githubusercontent.com/70814400/214188426-f85a9e5b-8323-4d28-b324-2fedcc5f307f.png)

Make sure to add it to the newly created switch
***
Firewall with vyOS:

Go to virutal machines and create or register a virtual machine:

![image](https://user-images.githubusercontent.com/70814400/214434045-c0799768-cced-40a1-a856-440761fb59a8.png)

Store on the new datastore and continue until you configure the system specs.

Create a new network adapter and set the following settings: 

![image](https://user-images.githubusercontent.com/70814400/214434528-f5b65909-30a6-4b0e-81b2-9300f03c0bd4.png)

![image](https://user-images.githubusercontent.com/70814400/214434558-76202627-1c23-4441-9ff5-ed11e44ef3be.png)

![image](https://user-images.githubusercontent.com/70814400/214434575-fc4698a4-faed-43dc-bdeb-5f4b3b6254d5.png)

Confirm settings and finish.

Turn the VM on and open the console in a new tab or window.

Install Image -> settings at default.

Once the image has been installed and the box has been restarted, login and go into the config mode. 

Hardware IDs will be removed for an easier time when making copies of the machine.

Use the following command for each interface (see available interfaces with `show interfaces`: 

![image](https://user-images.githubusercontent.com/70814400/214436976-6a4fb662-d9f2-45af-9938-a3d15637edd9.png)

commit -> save

Set DHCP for eth0:

`set interfaces ethernet eth0 address dhcp`

Set SSH:

![image](https://user-images.githubusercontent.com/70814400/214437344-f786768e-e026-48da-8aa8-5e9cb166fb0f.png)

Power off system after the changes have been saved. Remove CDROM so that image on CD is not cloned. DATASTORE ISO --> HOST DEVICE in settings

Create a snapshot of the system once CDROM has been removed and system is off.

Set 2nd network device to the 480-WAN and boot the system up.

set the password to your liking: `set system login user vyos authentication plaintext-password <password>`

Delete the dhcp from eth0: `delete interfaces ethernet eth0 address dhcp `

`set interfaces ethernet eth0 address 192.168.7.COLUMN=G/SUBMASK` **Confirm connection by pinging gateway

![image](https://user-images.githubusercontent.com/70814400/214439679-77cef4cd-481b-4b72-b5d8-f8e79110c53c.png)

![image](https://user-images.githubusercontent.com/70814400/214439891-e4a7ce43-258f-4ea8-b7bd-5d311ce9454f.png)

![image](https://user-images.githubusercontent.com/70814400/214440006-96cdbfa6-6e8c-4d63-9325-92da68b49df4.png)

DNS FORWARDING:

![image](https://user-images.githubusercontent.com/70814400/214440218-50b2ec53-ebef-413d-94ef-f8e67d761c8f.png)
![image](https://user-images.githubusercontent.com/70814400/214440268-bb7262a2-34aa-4869-bba5-954f514470c0.png)


NAT RULE: 

![image](https://user-images.githubusercontent.com/70814400/214440534-ae02dce0-0f23-454b-b214-55819f10b156.png)

Host name:
![image](https://user-images.githubusercontent.com/70814400/214440612-f1972083-eb74-485a-b6a9-84cd22bbb28d.png)


***

XUBUNTU VM INSTALL AND SET UP:

Install the VM using the same method for the vyOS installation except change the following setttings:

![image](https://user-images.githubusercontent.com/70814400/214655004-840be9d7-3863-4f27-873a-c79d9e8be9e4.png)

![image](https://user-images.githubusercontent.com/70814400/214655033-793da027-fbd8-43f0-a449-6c6dc50eeff1.png)

![image](https://user-images.githubusercontent.com/70814400/214655059-a6efd68f-b92f-44b4-8330-5a623ce73321.png)

Install XUbuntu using the default settings.

Run the XUbuntu script on the new machine: (https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-desktop.sh)

Wget -> run with `sh`

Shutdown -> remove CDROM and create a snapshot -> Switch Net to 480-WAN

Add a new sudo user and delete the user created when first installing XUbuntu

Connecting the box to the net:

![image](https://user-images.githubusercontent.com/70814400/214674033-68be22d3-517d-4ddd-bd82-2c6e8128fff4.png)

Set hostname: `sudo hostnamectl set-hostname xubuntuwan`