4.1: 

`Install-WindowsFeature Adcs-Cert-Authority -IncludeManagementTools` - performs installation and configuration of the Active Directory Certificate Services (AD CS) Certification Authority (CA) role service

`Install-AdcsCertificationAuthority -CAType EnterpriseRootCa -CryptoProviderName "ECDSA_P256#Microsoft Software Key Storage Provider" -KeyLength 256 -HashAlgorithmName SHA256` - installs a new Enterprise Root CA using the provider named ECDSA_P256 Microsoft Software Key Storage Provider, key length of 256, and the hash algorithm named SHA 256.

4.2:

