这是个条件判断的api，一般用于必须要处理特定平台的编译逻辑的场合。。通常跟lua的if语句配合使用，例如：

```lua
-- 如果当前编译模式是debug
if modes("debug") then

    -- 添加DEBUG编译宏
    add_defines("DEBUG")

    -- 启用调试符号
    set_symbols("debug")

    -- 禁用优化
    set_optimize("none")

end

-- 如果是release或者profile模式
if modes("release", "profile") then

    -- 如果是release模式
    if modes("release") then
        
        -- 隐藏符号
        set_symbols("hidden")

        -- strip所有符号
        set_strip("all")

        -- 忽略帧指针
        add_cxflags("-fomit-frame-pointer")
        add_mxflags("-fomit-frame-pointer")

    -- 如果是profile模式
    else
    
        -- 启用调试符号
        set_symbols("debug")

    end

    -- 添加扩展指令集
    add_vectorexts("sse2", "sse3", "ssse3", "mmx")
end
```

目前支持的编译模式有：debug, release, profile

注： 虽然xmake内建提供了这三种编译模式的支持，但为了更加灵活配置，默认情况下这三个生成的程序是没有区别，需要用户自己在工程描述的时候，自行进行配置，就如上面的配置一样。。。 

如果觉得自己手写觉得麻烦，完全可以用上面的例子作为模板，直接copy到项目xmake.lua根描述文件中就行了，放在所有add_target/set_target的最上面，那么这些设置将会作为全局默认设置，除非后续在目标相关设置中去覆盖它。。

其中debug、release模式就不用多说了，profile主要在性能分析的时候使用，这个时候一般是作为release来编译，但是保留了debug的符号。。。