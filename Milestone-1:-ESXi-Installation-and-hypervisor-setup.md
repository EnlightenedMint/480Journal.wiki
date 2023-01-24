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