1. Connected Managerial Client to ASDF Domain Controller using PSSession.
 - Edited TrustedHosts



```shell
Set-Item wsman:\localhost\Client\TrustedHosts -value (Your Domain Controller's IP)


```
```shell

New-PSSession -ComputerName (Your Domain Controller's IP) -Credential (Get-Credential)


```
```shell
Enter-PSSession (Your Domain Controller's IP) -Credential (Get-Credential)
```


2. Used SConfig to change to static IP address for Domain Controller, verified gateway is by default a .2 gateway
3. Changed DNS Server to the static IP we set (ourself)
