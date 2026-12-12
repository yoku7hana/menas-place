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
