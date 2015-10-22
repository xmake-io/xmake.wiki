如果某个自动检测选项、手动设置选项被启用，那么可以通过options接口来判断，例如：

```lua

-- 如果手动启用了xmake f --demo=true选项
if options("demo") then
   
    -- 编译demo目录下的代码
    add_subdirs("src/demo")
end
```
