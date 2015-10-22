设置项目版本，可以放在xmake.lua任何地方，一般放在最开头，例如：

```lua

-- version
set_version("1.5.1")

```

以tbox为例，如果调用[set_config_h](set_config_h)设置了config.h，那么会自动生成如下宏：

```c
// version
#define TB_CONFIG_VERSION "1.5.1"
#define TB_CONFIG_VERSION_MAJOR 1
#define TB_CONFIG_VERSION_MINOR 5
#define TB_CONFIG_VERSION_ALTER 1
#define TB_CONFIG_VERSION_BUILD 201510220917
```