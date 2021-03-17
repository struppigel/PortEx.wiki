The imphash is part of the tools package.

```
import package com.github.katjahahn.tools;

File file = new File("WinRar.exe");
String imphash = ImpHash.createString(file);
System.out.println(imphash);
```