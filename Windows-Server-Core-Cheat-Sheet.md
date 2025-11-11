# Sysprep

```pwsh
C:\Windows\System32\Sysprep\sysprep.exe /generalize /shutdown /oobe /mode:vm
```

# Active Directory Domain Controller

Assuming `ad.example.com`

1. Set computer name to `DC01` (option 2)
2. Set static IP address (option 8)
3. Install Updates (option 6)
4. (optional) Enable remote desktop (option 7)
5. Enter PowerShell (option 15) and then...
6. OPTION A - Minimal Install w/ dcpromo (Level 10 for Windows 2025) \
   See <https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dcpromo> for options.
   ```pwsh
      $pass = "CHANGE ME HERE"
   $domain = "ad.example.com"
   $adlevel = 10
   dcpromo.exe /unattend `
      /NewDomain:forest /ReplicaOrNewDomain:Domain `
      /NewDomainDNSName:"$domain" `
      /DomainLevel:"$adlevel" /ForestLevel:"$adlevel" `
      /SafeModeAdminPassword:"$pass" `
      /RebootOnSuccess:Yes
   ```
7. OPTION B - Full component install
   ```pwsh
   Install-WindowsFeature -Name AD-Domain-Services -IncludeAllSubFeature -IncludeManagementTools
   Get-Command -Module ADDSDeployment
   Get-Help Install-ADDSForest
   ```
   ```pwsh
   $domain = ad.example.com
   Install-ADDSForest -DomainName $domain
   ```
8. Install RDS Licensing Server via Server Manager
   ```pwsh
   Install-WindowsFeature RDS-Licensing –IncludeAllSubFeature -IncludeManagementTools
   ```
9. TODO figure out how to install Windows Admin Center web interface
   ```pwsh
   curl.exe -L -o wac.exe https://aka.ms/WACdownload
   .\wac.exe
   ```