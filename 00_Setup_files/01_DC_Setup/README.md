# 01 Installing the Domain Controller  

1. Used `sconfig` to:
    - Change the hostname
    - CHange the IP Address to static
    - Change the DNS Server to our own IP address

2. Install the Active Directory Windows Feature

```shell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools

```