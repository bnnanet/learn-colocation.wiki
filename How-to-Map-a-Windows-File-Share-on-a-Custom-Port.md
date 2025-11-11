This only works on Windows 11+ or Windows Server 2025+

```pwsh
# 1. Read masked password
$pass = (Read-Host 'Network Shares Password' -AsSecureString)

# 2. Create credential object from password
$cred = New-Object System.Management.Automation.PSCredential('username', $pass)

# 3. Map share on non-standard port (for Comcast, etc)
New-SmbMapping -LocalPath G: -RemotePath \\fs1.example.com\Data -TcpPort 80445 -Persistent $true -Credential $cred
```