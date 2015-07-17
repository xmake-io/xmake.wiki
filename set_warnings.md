设置当前目标的编译的警告级别，一般支持一下几个级别：

* none：禁用所有警告
* less：启用较少的警告
* more：启用较多的警告
* all： 启用所有警告
* error： 将所有警告作为编译错误

这个api的参数是可以混合添加的，例如

```lua
-- 启用所有警告，并且作为编译错误处理
set_warnings("all", "error")
```

这个api不一定非得在add_target/set_target之后调用，如果当前没有目标，调用这个api将会设置到全局模式。。

当然如果后续add_target之后又设置了其他警告模式，优先使用target的警告模式。。。