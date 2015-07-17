为当前目标添加链接库。。

```lua
add_target("xxxx")

    -- 添加对libtest.a的链接，相当于 -ltest 
    add_links("test")
```