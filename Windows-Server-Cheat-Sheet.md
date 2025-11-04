# Create Users from CSV

```pwsh
Import-Csv ./users.csv | ForEach-Object {
   $secpw = ConvertTo-SecureString $_.Password -AsPlainText -Force
   New-ADUser -SamAccountName $_.Username `
              -UserPrincipalName "$($_.Username)@domain.local" `
              -GivenName $_.FirstName `
              -Surname $_.LastName `
              -Name "$($_.FirstName) $($_.LastName)" `
              -AccountPassword $secpw `
              -Enabled $true `
              -CannotChangePassword $true `
              -Path "OU=Users,DC=domain,DC=local"
}
```

```pwsh
# don't read password
#$pass = ConvertTo-SecureString 'the-password' -AsPlainText -Force
$pass = Read-Host 'Account Password' -AsSecureString
$cred = New-Object System.Management.Automation.PSCredential('username', $pass)

# read password
New-SmbMapping -LocalPath G: -RemotePath \\fs1.bnna.net\Thing-Share -TcpPort 44580 -Persistent $true -Credential $cred
```

# Remap Users Folder

The **Home Folder** / Home Directory setting is NOT what you think - it's a legacy environment setting that has no affect other than creating the directory with the correct permissions on first login or so. See <https://serverfault.com/a/984233/93930>.

What you need is Folder Redirection and (possibly) Roaming User Profiles.
See <https://learn.microsoft.com/en-us/windows-server/storage/folder-redirection/deploy-roaming-user-profiles> (on [argive.org](https://web.archive.org/web/20251104014025/https://learn.microsoft.com/en-us/windows-server/storage/folder-redirection/deploy-roaming-user-profiles)).

## Start Menu: Pinned Items

https://learn.microsoft.com/en-us/windows/configuration/start/layout?tabs=intune-10%2Cgpo-11&pivots=windows-11