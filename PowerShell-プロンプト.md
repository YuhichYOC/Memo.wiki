MyDocuments に WindowsPowerShell ディレクトリを作成  
Microsoft.PowerShell_profile.ps1  

```bash
function global:prompt {
  $now = Get-Date -format “yyyy/MM/dd HH:mm:ss”
  Write-Host($now + “ “) -nonewline
  return “> “
}
```