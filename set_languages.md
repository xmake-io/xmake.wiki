设置目标代码编译的语言标准，如果当前没有目标存在，将会设置到全局模式中。。。

目前主要有以下标准：

```lua

-- 设置c代码标准：ansi， c++代码标准：c++98
set_languages("ansi", "cxx98")

-- 设置c代码标准：c89， c++代码标准：gnu++98
set_languages("c89", "gnuxx98")

-- 设置c代码标准：gnu89， c++代码标准：c++11
set_languages("gnu89", "cxx11")

-- 设置c代码标准：c99， c++代码标准：gnu++11
set_languages("c99", "gnuxx11")

-- 设置c代码标准：gnu99， c++代码标准：c++14
set_languages("gnu99", "cxx14")

-- 设置c++代码标准：gnu++14
set_languages("gnuxx14")
```

注：并不是设置了指定的标准，编译器就一定会按这个标准来编译，毕竟每个编译器支持的力度不一样，但是xmake会尽最大可能的去适配当前编译工具的支持标准。。。

例如：

windows下vs的编译器并不支持按c99的标准来编译c代码，只能支持到c89，但是xmake为了尽可能的支持它，所以在设置c99的标准后，xmake会强制按c++代码模式去编译c代码，从一定程度上解决了windows下编译c99的c代码问题。。用户不需要去额外做任何修改。。

