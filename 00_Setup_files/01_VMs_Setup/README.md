# 00 - Installed Virtual Machines


1. Installed Windows Server 2022 as a virtual machine in VMWare Workstation using the CLI version
    - Spun up 2 Windows Server 2022 virtual machines
    - Base Windows Server 2022 Template (for cloning purposes)
    - "ASDF DC-1" being the CLI Windows Server 2022 instance
    
```shell
    Set-SConfig -AutoLaunch $false
```
   
- Installed VMWare Tools


2. Installed Windows 11 as a virtual machine in VMWare Workstation
    - Bypassed TPM and Secure Boot using command line during installation for use of linking cloned versions of template workstations
        - During install, press Shift + F10 to open command prompt, then run the "regedit" command.
        - Add a new key in the "Setup" folder.
            - Right click on "Setup" then select "New > Key". 
            - Name the key "LabConfig" and add a new "DWORD (32-bit) Value"
            - Inside the LabConfig folder, create another new DWORD key and name it "BypassTPMCheck" and double-click the file and change the value to 1.
            - Create a second new DWORD key and name it "BypassRAMCheck" and set the value to 1 as well.
            - Create a third new DWORD key and name it "BypassSecureBootCheck" and set the value to 1.

    - Make sure the Windows 11 instance you install is the Pro version as Pro is the minimum level required to join an Active Directory domain.
3. Spun up 3 different versions of our workstations
    - Base Windows 11 Pro template
    - "ASDF" (Domain name) Managerial Client
        - Managerial client is planned to be the remote powershell session Administrator for the domain controller
    - "ASDF WS-1" which is just a functioning workstation to play around with in the domain.
4. Using ASDF WS-1, we change the DNS settings on this VM as well.
    - Using the same commands as in 02_DC_Setup's README as well.

```shell
Get-NetIPAddress
```

```shell
Get-DNSClientServerAddress
```

```shell
Set-DNSClientServerAddress -InterfaceIndex (Your Domain Controller's interface index) -ServerAddresses (Domain controller's IP address)
```

Then, just like the managerial client, this command joins the workstation to the existing domain after the DNS server changes.

```shell
Add-Computer -DomainName ASDF.com -Credential ASDF\Administrator -Force -Restart
```