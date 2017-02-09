### 新版接口文档

wiki上的文档已停止维护，后续会逐步迁移到新的 [接口文档地址](http://xmake.io/#/zh/manual)

### 老版接口文档

根域api
 * [set_project](set_project)：设置工程名
 * [set_version](set_version)：设置工程版本
 * [add_subdirs](add_subdirs)：添加子工程目录
 * [add_subfiles](add_subfiles)：添加子工程文件
 * [add_plugindirs](add_plugindirs)：添加插件目录
 * [add_packagedirs](add_packagedirs)：添加包目录

条件判断api
 * [is_os](is_os)：判断当前构建的操作系统
 * [is_arch](is_arch)：判断当前编译架构
 * [is_plat](is_plat)：判断当前编译平台
 * [is_mode](is_mode)：判断编译模式
 * [is_kind](is_kind)：判断编译类型
 * [is_option](is_option)：判断选项是否启用

target目标设置api
 * [target](target)：定义工程目标
 * [set_kind](set_kind)：设置目标编译类型
 * [set_strip](set_strip)：设置是否strip信息
 * [set_options](高级特性之自定义选项)：设置关联选项，覆盖已有设置
 * [set_symbols](set_symbols)：设置符号信息
 * [set_warnings](set_warnings)：设置警告级别
 * [set_optimize](set_optimize)：设置优化级别
 * [set_languages](set_languages)：设置代码语言标准
 * [set_headerdir](set_headerdir)：设置头文件安装目录
 * [set_targetdir](set_targetdir)：设置生成目标文件目录
 * [set_objectdir](set_objectdir)：设置对象文件生成目录
 * [on_build](高级特性之自定义脚本使用)：自定义编译脚本
 * [on_clean](高级特性之自定义脚本使用)：自定义清理脚本
 * [on_package](高级特性之自定义脚本使用)：自定义打包脚本
 * [on_install](高级特性之自定义脚本使用)：自定义安装脚本
 * [on_uninstall](高级特性之自定义脚本使用)：自定义卸载脚本
 * [on_run](高级特性之自定义脚本使用)：自定义运行脚本
 * [before_build](高级特性之自定义脚本使用)：在构建之前执行一些自定义脚本
 * [before_clean](高级特性之自定义脚本使用)：在清除之前执行一些自定义脚本
 * [before_package](高级特性之自定义脚本使用)：在打包之前执行一些自定义脚本
 * [before_install](高级特性之自定义脚本使用)：在安装之前执行一些自定义脚本
 * [before_uninstall](高级特性之自定义脚本使用)：在卸载之前执行一些自定义脚本
 * [before_run](高级特性之自定义脚本使用)：在运行之前执行一些自定义脚本
 * [after_build](高级特性之自定义脚本使用)：在构建之后执行一些自定义脚本
 * [after_clean](高级特性之自定义脚本使用)：在清除之后执行一些自定义脚本
 * [after_package](高级特性之自定义脚本使用)：在打包之后执行一些自定义脚本
 * [after_install](高级特性之自定义脚本使用)：在安装之后执行一些自定义脚本
 * [after_uninstall](高级特性之自定义脚本使用)：在卸载之后执行一些自定义脚本
 * [after_run](高级特性之自定义脚本使用)：在运行之后执行一些自定义脚本
 * [set_config_h](set_config_h)：设置自动生成的配置头文件路径
 * [set_config_h_prefix](set_config_h)：设置自动生成的头文件中宏定义命名前缀
 * [add_deps](add_deps)：添加子工程目标依赖
 * [add_links](add_links)：添加链接库名
 * [add_files](add_files)：添加源代码文件
 * [add_headers](add_headers)：添加安装的头文件
 * [add_linkdirs](add_linkdirs)：添加链接库搜索目录
 * [add_includedirs](add_includedirs)：添加头文件搜索目录
 * [add_defines](add_defines)：添加宏定义
 * [add_undefines](add_undefines)：取消宏定义
 * [add_defines_h](add_defines_h)：添加宏定义到头文件
 * [add_undefines_h](add_undefines_h)：取消宏定义到头文件
 * [add_cflags](add_cflags)：添加c编译选项
 * [add_cxflags](add_cxflags)：添加c/c++编译选项
 * [add_cxxflags](add_cxxflags)：添加c++编译选项
 * [add_mflags](add_mflags)：添加objc编译选项
 * [add_mxflags](add_mxflags)：添加objc/objc++编译选项
 * [add_mxxflags](add_mxxflags)：添加objc++编译选项
 * [add_ldflags](add_ldflags)：添加链接选项
 * [add_arflags](add_arflags)：添加静态库归档选项
 * [add_shflags](add_shflags)：添加动态库链接选项
 * [add_cfuncs](高级特性之批量检测库函数)：添加c库函数检测
 * [add_cxxfuncs](高级特性之批量检测库函数)：添加c++库函数接口
 * [add_options](高级特性之自定义选项)：添加选项关联
 * [add_languages](add_languages)：添加语言标准
 * [add_vectorexts](add_vectorexts)：添加向量扩展指令

option选项设置api
 * [option](高级特性之自定义选项)：定义选项
 * [set_default](高级特性之自定义选项)：设置默认值
 * [set_showmenu](高级特性之自定义选项)：设置是否启用菜单显示
 * [set_category](高级特性之自定义选项)：设置选项分类，仅用于菜单显示
 * [set_warnings](高级特性之自定义选项)：设置编译警告级别
 * [set_optimize](高级特性之自定义选项)：设置编译优化选项
 * [set_languages](高级特性之自定义选项)：设置语言标准
 * [set_description](高级特性之自定义选项)：设置菜单显示描述
 * [add_bindings](高级特性之选项绑定)：添加关联选项，同步启用和禁用
 * [add_rbindings](高级特性之选项绑定)：添加逆向关联选项，同步启用和禁用
 * [add_links](高级特性之自定义选项)：添加链接库
 * [add_linkdirs](高级特性之自定义选项)：添加链接搜索目录
 * [add_includedirs](高级特性之自定义选项)：添加头文件搜索目录
 * [add_cincludes](高级特性之自定义选项)：添加c头文件检测
 * [add_cxxincludes](高级特性之自定义选项)：添加c++头文件检测
 * [add_cfuncs](高级特性之自定义选项)：添加c函数检测
 * [add_cxxfuncs](高级特性之自定义选项)：添加c++函数检测
 * [add_ctypes](高级特性之自定义选项)：添加c类型检测
 * [add_cxxtypes](高级特性之自定义选项)：添加c++类型检测
 * [add_cflags](高级特性之自定义选项)：添加c编译选项
 * [add_cxflags](高级特性之自定义选项)：添加c/c++编译选项
 * [add_cxxflags](高级特性之自定义选项)：添加c++编译选项
 * [add_mflags](高级特性之自定义选项)：添加objc编译选项
 * [add_mxflags](高级特性之自定义选项)：添加objc/objc++编译选项
 * [add_mxxflags](高级特性之自定义选项)：添加objc++编译选项
 * [add_ldflags](高级特性之自定义选项)：添加链接选项
 * [add_arflags](高级特性之自定义选项)：添加静态库归档选项
 * [add_shflags](高级特性之自定义选项)：添加动态库链接选项
 * [add_vectorexts](高级特性之自定义选项)：添加向量扩展指令
 * [add_defines](高级特性之自定义选项)：添加宏定义
 * [add_defines_if_ok](高级特性之自定义选项)：如果检测选项通过，则添加宏定义
 * [add_defines_h_if_ok](高级特性之自定义选项)：如果检测选项通过，则添加宏定义到配置头文件
 * [add_undefines](高级特性之自定义选项)：取消宏定义
 * [add_undefines_if_ok](高级特性之自定义选项)：如果检测选项通过，则取消宏定义
 * [add_undefines_h_if_ok](高级特性之自定义选项)：如果检测选项通过，则在配置头文件中取消宏定义

task任务api
 * [set_menu](高级特性之自定义task任务)：设置任务菜单
 * [set_category](高级特性之自定义task任务)：设置任务类别
 * [on_run](高级特性之自定义task任务)：自定义任务脚本

platform平台api
 * set_os
 * set_menu
 * set_hosts
 * set_archs
 * set_checker
 * set_tooldirs
 * on_load

template模板api
 * set_description
 * set_projectdir
 * add_macros
 * add_macrofiles