添加子工程目录，每个子工程对应一个xmake.lua的工程描述文件。

虽然一个xmake.lua也可以描述多个子工程模块，但是如果工程越来越大，越来越复杂，适当的模块化是很有必要的。。

这就需要add_subdirs了，将每个子模块放到不同目录中，并为其建立一个新的xmake.lua独立去维护它，例如：

```
./tbox
├── src
│   ├── demo
│   │   └── xmake.lua (用来描述测试模块)
│   └── tbox
│       └── xmake.lua（用来描述libtbox库模块）
└── xmake.lua（用该描述通用配置信息，以及对子模块的维护）
```

在tbox/xmake.lua中通过add_subdirs将拥有xmale.lua的子模块的目录，添加进来，就可以了，例如：

```lua

-- 添加libtbox库模块目录
add_subdirs("src/tbox") 

-- 如果xmake f --demo=y，启用了demo模块，那么包含demo目录
if is_option("demo") then 
    add_subdirs("src/demo") 
end
```

默认情况下，xmake会去编译在所有xmake.lua中描述的所有target目标，如果只想编译指定目标，可以执行：

```bash
# 仅仅编译tbox库模块
xmake tbox

# 仅仅重新编译demo模块
xmake -r demo
```

需要注意的是，每个子xmake.lua中所有的路径设置都是相对于当前这个子xmake.lua所在的目录的，都是相对路径，这样方便维护