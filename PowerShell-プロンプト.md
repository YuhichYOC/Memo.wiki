```bash
function global:prompt {
  $now = Get-Date -format “yyyy/MM/dd HH:mm:ss”
  Write-Host($now + “ “) -nonewline
  return “> “
}
```