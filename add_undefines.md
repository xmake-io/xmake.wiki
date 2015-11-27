删除宏定义，例如：

```lua
add_undefines("DEBUG")
```

相当于设置了编译选项：

```
-UDEBUG 
```

在代码中相当于：

```c
#undef DEBUG
```