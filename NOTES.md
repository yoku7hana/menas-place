# Notes 笔记

## 数字符（不含空白）

```powershell
((Get-Content .\text.txt -Raw) -replace '\s','').Length
```
