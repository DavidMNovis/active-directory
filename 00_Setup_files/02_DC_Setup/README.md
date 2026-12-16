# 01 Installing the Domain Controller  

1. Use `sconfig` to:
    - Change the hostname
    - Change the IP address to static
    - Change the DNS server to our own IP address

2. Install the Active Directory Windows Feature
    
```shell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```
- Added a new domain name "ASDF.com"

```shell
Import-Module ADDSDeployment
```
```shell
Install-ADDSForest
```


```shell
Get-NetIPAddress
```
The DNS server changes automatically to a loop address, I changed it to a "preferred DNS server" which was the domain controller's static IP address we changed earlier.

```shell
Set-DNSClientServerAddress -InterfaceIndex (Your interface index) -ServerAddresses (Your domain controller's IP)
``` 
Getting your DNS Address

```shell
Get-DNSClientServerAddress
```

This will give you both the interface index and show you your NIC's server address.

# Joining the Workstation to the domain



```shell
Add-Computer -DomainName ASDF.com -Credential ASDF\Administrator -Force -Restart
```