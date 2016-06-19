这个doxygen插件比较简单，说白了就是一键生成工程文档，只需要执行下面这行命令就行了

```bash
xmake doxygen
```

当然你也可以指定输出目录，可以工程源码目录：

```bash
xmake doxygen -o /tmp/output project/src
```

生成的文档中，工程名和版本号，就是xmake.lua中通过如下两条api设置的：

```lua

-- 设置工程名
set_project("tbox")

-- 设置版本号
set_version("v1.5.1")
```