判断当前是否编译的是动态库还是静态库

一般用于如下场景：

```lua

target("test")
    -- 通过配置设置目标的kind
    set_kind("$(kind)")
    add_files("src/*c")
    
    -- 如果当前编译的是静态库，那么添加指定文件
    if is_kind("static") then
        add_files("src/xxx.c")
    end

```

编译配置的时候，可手动切换，编译类型：

```lua

-- 编译静态库
xmake f -k static
xmake

-- 编译动态库
xmake f -k shared
xmake
```