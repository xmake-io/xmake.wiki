设置目标的编译优化等级，如果当前没有通过set_target/add_target设置目标，那么将会设置到全局状态中，影响所有后续的目标。

目前主要支持一下几个级别：

```lua
-- 禁用优化
set_optimize("none")

-- 快速优化
set_optimize("fast")

-- 更快的优化
set_optimize("faster")

-- 最快运行速度的优化
set_optimize("fastest")

-- 最小化代码优化
set_optimize("smallest")

-- 过度优化
set_optimize("aggressive")
```

