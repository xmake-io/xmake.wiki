添加一个新的目标，后续如果没出现set_target或者add_target， 那么对目标的所有设置参数都是针对这个目标对象

```lua
-- 添加目标demo，并进入demo设置模式
add_target("demo")

    -- 一些对demo的设置参数
    -- ...
```