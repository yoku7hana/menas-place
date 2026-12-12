# Notes 笔记

## 数字数（藏文）

一个字 = 一块字，或一个点 ་，或一条竖线 །。

块 = 基字连同上下的叠字与元音；前后的字各算一块。
སྐྱེས = 2 字（སྐྱེ + ས），ཕྱོགས = 3 字（ཕྱོ + ག + ས）。

```powershell
$t = (Get-Content .\text.txt -Raw -Encoding utf8) -replace '\s',''
([regex]::Matches($t,'[\u0F40-\u0F6C\u0F0B\u0F0D]')).Count
```

必须带 `-Encoding utf8`：PS 5.1 默认按 ANSI 读 UTF-8，结果会翻倍。

## 数字数（藏文和其他全部）

```powershell
$t = (Get-Content .\MPRS_0001.txt -Encoding utf8 | Where-Object { $_ -notmatch '^[_=\s]+$' }) -join "`n"
($t -replace '\s','' -replace '[\u0F71-\u0F84\u0F90-\u0FBC]','').Length
```
