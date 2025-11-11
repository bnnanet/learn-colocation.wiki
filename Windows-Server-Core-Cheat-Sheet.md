# Sysprep

```pwsh
C:\Windows\System32\Sysprep\sysprep.exe /generalize /shutdown /oobe /mode:vm
```

# Active Directory Domain Controller

Assuming `ad.example.com`

1. Set static IP address
2. Set computer name to `DC01`
3. Install `AD-Domain-Services` and `ADDSForest`
4. Install RDS Licensing Server

```pwsh
dcpromo.exe /unattend /NewDomain:forest /ReplicaOrNewDomain:Domain /NewDomainDNSName:ad.example.com /DomainLevel:4 /ForestLevel:4 /SafeModeAdminPassword:"P@ssw0rd"
```

```pwsh
Install-WindowsFeature -Name AD-Domain-Services -IncludeAllSubFeature -IncludeManagementTools
Get-Command -Module ADDSDeployment
Get-Help Install-ADDSForest
```

```pwsh
$domain = ad.example.com
Install-ADDSForest -DomainName $domain
```

```pwsh
Install-WindowsFeature RDS-Licensing –IncludeAllSubFeature -IncludeManagementTools
```

```pwsh
curl.exe -L -o wac.exe https://aka.ms/WACdownload
.\wac.exe
```