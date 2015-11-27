add_subfiles的作用域add_subdirs类似，唯一的区别就是：这个接口直接指定xmake.lua文件所在的路径，而不是目录，例如：

```lua
add_subfiles("src/tbox/xmake.lua")
```