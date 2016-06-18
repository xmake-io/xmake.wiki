设置当前目标的strip模式，目前支持一下模式：

* debug: 链接的时候，strip掉调试符号
* all: 链接的时候，strip掉所有符号，包括调试符号

这个api一般在release模式下使用，可以生成更小的二进制程序。。

新版本：

```lua
target("xxxx")
    set_strip("all")
```

v1.0.x:

```lua
add_target("xxxx")
    set_strip("all")
```

这个api不一定非得在target之后使用，如果没有target指定，那么将会设置到全局模式。。