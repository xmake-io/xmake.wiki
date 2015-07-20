设置目标的符号模式，如果当前没有通过set_target/add_target设置目标，那么将会设置到全局状态中，影响所有后续的目标。

目前主要支持一下几个级别：

```lua
-- 添加调试符号
set_symbols("debug")

-- 不添加调试符号，设置符号不可见
set_symbols("hidden")

-- 添加调试符号, 设置符号不可见
set_symbols("debug", "hidden")
```

如果没有调用这个api，默认是禁用调试符号的。。