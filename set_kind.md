设置目标类型，一般用于set_target之后，目前支持一下类型：

* binary: 二进制程序
* static: 静态库程序
* shared: 动态库程序

后续版本还会支持：application等其他类型。。。

```lua
set_target("demo")
    set_kind("binary")
```