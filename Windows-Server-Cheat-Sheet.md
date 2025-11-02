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