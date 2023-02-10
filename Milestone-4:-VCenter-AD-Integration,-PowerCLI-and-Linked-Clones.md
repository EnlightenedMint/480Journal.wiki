4.1: 

`Install-WindowsFeature Adcs-Cert-Authority -IncludeManagementTools` - performs installation and configuration of the Active Directory Certificate Services (AD CS) Certification Authority (CA) role service

`Install-AdcsCertificationAuthority -CAType EnterpriseRootCa -CryptoProviderName "ECDSA_P256#Microsoft Software Key Storage Provider" -KeyLength 256 -HashAlgorithmName SHA256` - installs a new Enterprise Root CA using the provider named ECDSA_P256 Microsoft Software Key Storage Provider, key length of 256, and the hash algorithm named SHA 256.

![image](https://user-images.githubusercontent.com/70814400/217391668-e886616b-8fae-43ad-a34f-7d566d9b5061.png)
![image](https://user-images.githubusercontent.com/70814400/217391732-598085e9-758e-4873-b7f9-80fd90a624e3.png)
![image](https://user-images.githubusercontent.com/70814400/217391852-86f55232-13e8-468d-b36f-0874a350a7e0.png)

Fill out info and acknowledge the node reboot

![image](https://user-images.githubusercontent.com/70814400/217392362-21a849fe-e1af-4756-9f3c-65f1831f84a5.png)

Create an OU in AD users and computers
![image](https://user-images.githubusercontent.com/70814400/217392626-ddde88de-3866-45d7-a4a6-5c3f2c5f3685.png)

Create sub OU
![image](https://user-images.githubusercontent.com/70814400/217392704-5ab32866-eb82-4c80-b3e0-9088fc802dc8.png)
![image](https://user-images.githubusercontent.com/70814400/217392854-616da85e-a671-41d9-ad73-2af613cab4ba.png)

On XUbuntu WAN run:

`openssl s_client -connect dc1:636 -showcerts`

Copy cert to management box

-

Move your named admin from default location to 480/Accounts OU

-

![image](https://user-images.githubusercontent.com/70814400/217593255-18224b0b-f5b5-4167-a28e-14a9c8647f68.png)

![image](https://user-images.githubusercontent.com/70814400/217600199-3f6f2ee2-7b23-425f-affe-a6efa925a23f.png)

![image](https://user-images.githubusercontent.com/70814400/217601304-c6986d27-801e-4192-bad5-ed51f81597d2.png)

![image](https://user-images.githubusercontent.com/70814400/217601562-288fb09a-c347-41a8-9f88-0657db77c069.png)

![image](https://user-images.githubusercontent.com/70814400/217601746-4bc3643a-6629-4a73-adc0-6357d922bb78.png)


4.2:

Installed dependencies on XUbuntu from the following URL: greenmountaincyber.com/docs/topics/vmware/powercli/xubuntu-dependencies

![image](https://user-images.githubusercontent.com/70814400/218185640-ed1620ca-3f7e-4412-a17f-81c7e1d737ab.png)
