设置目标类型，目前支持的类型有：

* binary: 二进制程序
* static: 静态库程序
* shared: 动态库程序

新版本：

```lua
target("demo")
    set_kind("binary")
```

v1.0.x：

```lua
set_target("demo")
    set_kind("binary")
```