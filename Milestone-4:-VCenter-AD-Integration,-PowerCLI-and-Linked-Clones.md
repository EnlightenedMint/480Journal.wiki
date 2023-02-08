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




4.2:

