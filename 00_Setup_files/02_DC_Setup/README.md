# 01 Installing the Domain Controller  

1. Use `sconfig` to:
    - Change the hostname
    - Change the IP address to static
    - Change the DNS server to our own IP address

2. Install the Active Directory Windows Feature

```shell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools

Import-Module ADDSDeployment

Install-ADDSForest
```
Added a new domain name "ASDF.com"

```shell
Get-NetIPAddress
```

# Joining the Workstation to the domain



```shell
Add-Computer -DomainName ASDF.com -Credential ASDF\Administrator -Force -Restart
```