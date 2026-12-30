# Debug GPO

```powershell
Get-WinEvent -FilterHashtable @{
    LogName      = 'Application'
    ProviderName = 'Group Policy Drive Maps'
    Level        = 2,3
} -MaxEvents 20 | Format-List TimeCreated, Id, Message
```

```powershell
[Environment]::GetFolderPath('MyDocuments')
```
