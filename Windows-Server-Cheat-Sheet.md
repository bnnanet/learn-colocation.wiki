# Naming Guidelines

- **Forest**
  - a domain name that you own
  - either `ad.example.com` (if you own and use example.com)
  - or `example.net` (if you own but don't use example.net)
- **Domain Controllers**
  - `DC01`, `DC02`, etc
  - `dc01.ad.example.com`
- Remote Desktop Servers
  - `RDS01`, `RDS02`, etc
  - `rds01.ad.example.com`

See also <https://serverfault.com/questions/76715/windows-active-directory-naming-best-practices>.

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

# Remap User Directories

Here's the simple breakdown:

- **Roaming Profiles** are offline-first. They sync at sign on and sign off.
- **Redirected Folders** are online-first. They read and write to the network.
- **Offline Files** can be used to put a best-effort write-through cache on top of Redirected Folders (or any network share)
- **Home Directory** is where you get dropped in PowerShell. TODO: how to make this the same as the roaming profile?

# Remap Users Folder

The **Home Folder** / Home Directory setting is NOT what you think - it's a legacy environment setting that has no affect other than creating the directory with the correct permissions on first login or so. See <https://serverfault.com/a/984233/93930>.

What you need is Folder Redirection and (possibly) Roaming User Profiles.
See <https://learn.microsoft.com/en-us/windows-server/storage/folder-redirection/deploy-roaming-user-profiles> (on [archive.org](https://web.archive.org/web/20251104014025/https://learn.microsoft.com/en-us/windows-server/storage/folder-redirection/deploy-roaming-user-profiles)).

# How to Resize the OS Partition

## Disable Recovery Agent:

```pwsh
# 
reagentc /disable
```

## Option A: Remove the Recovery Partition

If things are so bad that you need the Recovery Partition, you're probably just going to reinstall and copy over important files and redo important config.

- Remove via Server Manager > Local > Disk Manager


## Option B: Move the Recovery Partition

- Backup
- Delete
- Create New
- Restore
- Re-enable Recovery Agent

See <https://superuser.com/a/1596291>.

Remove 

# Common Group Policies

Search for the specific path - such as `HideFirstRunExperience` at <https://gpsearch.azurewebsites.net/#15108>.

Copy from `C:\Windows\PolicyDefinitions` to create `C:\Windows\SYSVOL\domain\Policies\PolicyDefinitions`.

Policies are added 

Edge:
- https://learn.microsoft.com/en-us/deployedge/configure-microsoft-edge#1-download-and-install-the-microsoft-edge-administrative-template
- https://learn.microsoft.com/en-us/troubleshoot/windows-client/group-policy/create-and-manage-central-store
- https://www.microsoft.com/download/details.aspx?id=106254

Google Chrome:
- https://chromeenterprise.google/download/#chrome-browser-policies
- https://chromeenterprise.google/download/?modal-id=download-chrome#management-download
- https://dl.google.com/dl/edgedl/chrome/policy/policy_templates.zip

Brave:
- https://support.brave.app/hc/en-us/articles/360039248271-Group-Policy
- https://brave-browser-downloads.s3.brave.com/latest/policy_templates.zip

## Start Menu: Pinned Items

https://learn.microsoft.com/en-us/windows/configuration/start/layout?tabs=intune-10%2Cgpo-11&pivots=windows-11