为当前目标添加链接库。。一般这个要与 add_linkdirs配对使用。。。

新版本：

```lua
target("xxxx")

    -- 添加对libtest.a的链接，相当于 -ltest 
    add_links("test")

    -- 添加链接搜索目录
    add_linkdirs("$(buildir)/lib")
```

老版本 v1.0.x:

```lua
add_target("xxxx")

    -- 添加对libtest.a的链接，相当于 -ltest 
    add_links("test")

    -- 添加链接搜索目录
    add_linkdirs("$(buildir)/lib")
```

