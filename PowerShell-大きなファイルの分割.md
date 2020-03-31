```bash
$i=0; cat ./[ filename ] -ReadCount 10000 | % { $_ > [ filename ]$i.txt; $i++ }
```