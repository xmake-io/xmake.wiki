定义一个新的目标，可以重复调用这个api，进入target域修改设置

注：所有根域的设置，会全局影响所有target目标，但是不会影响option的定义

```lua

-- 在根域对所有target添加-DDEBUG的宏定义
add_defines("DEBUG")

-- 定义目标demo，并进入demo设置模式
target("demo")

    -- 一些对demo的设置参数
    -- ...

-- 重新进入demo目标域，添加test.c文件
target("demo")
    add_files("src/test.c")

-- add_defines("DEBUG") 对所有option域是没有影响的
option("module")
    ...
```