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
 * [on_build](高级特性之自定义脚本使用)
 * [on_clean](高级特性之自定义脚本使用)
 * [on_package](高级特性之自定义脚本使用)
 * [on_install](高级特性之自定义脚本使用)
 * [on_uninstall](高级特性之自定义脚本使用)
 * [on_run](高级特性之自定义脚本使用)
 * [before_build](高级特性之自定义脚本使用)
 * [before_clean](高级特性之自定义脚本使用)
 * [before_package](高级特性之自定义脚本使用)
 * [before_install](高级特性之自定义脚本使用)
 * [before_uninstall](高级特性之自定义脚本使用)
 * [before_run](高级特性之自定义脚本使用)
 * [after_build](高级特性之自定义脚本使用)
 * [after_clean](高级特性之自定义脚本使用)
 * [after_package](高级特性之自定义脚本使用)
 * [after_install](高级特性之自定义脚本使用)
 * [after_uninstall](高级特性之自定义脚本使用)
 * [after_run](高级特性之自定义脚本使用)
 * [set_config_h](set_config_h)
 * [set_config_h_prefix](set_config_h)
 * [add_deps](add_deps)
 * [add_links](add_links)
 * [add_files](add_files)
 * [add_headers](add_headers)
 * [add_linkdirs](add_linkdirs)
 * [add_includedirs](add_includedirs)
 * [add_defines](add_defines)
 * [add_undefines](add_undefines)
 * [add_defines_h](add_defines_h)
 * [add_undefines_h](add_undefines_h)
 * [add_cflags](add_cflags)
 * [add_cxflags](add_cxflags)
 * [add_cxxflags](add_cxxflags)
 * [add_mflags](add_mflags)
 * [add_mxflags](add_mxflags)
 * [add_mxxflags](add_mxxflags)
 * [add_ldflags](add_ldflags)
 * [add_arflags](add_arflags)
 * [add_shflags](add_shflags)
 * [add_cfuncs](高级特性之批量检测库函数)
 * [add_cxxfuncs](高级特性之批量检测库函数)
 * [add_options](高级特性之自定义选项)
 * [add_languages](add_languages)
 * [add_vectorexts](add_vectorexts)

option选项设置api
 * [option](高级特性之自定义选项)
 * [set_enable](高级特性之自定义选项)
 * [set_showmenu](高级特性之自定义选项)
 * [set_category](高级特性之自定义选项)
 * [set_warnings](高级特性之自定义选项)
 * [set_optimize](高级特性之自定义选项)
 * [set_languages](高级特性之自定义选项)
 * [set_description](高级特性之自定义选项)
 * [add_bindings](高级特性之选项绑定)
 * [add_rbindings](高级特性之选项绑定)
 * [add_links](高级特性之自定义选项)
 * [add_linkdirs](高级特性之自定义选项)
 * [add_includedirs](高级特性之自定义选项)
 * [add_cincludes](高级特性之自定义选项)
 * [add_cxxincludes](高级特性之自定义选项)
 * [add_cfuncs](高级特性之自定义选项)
 * [add_cxxfuncs](高级特性之自定义选项)
 * [add_ctypes](高级特性之自定义选项)
 * [add_cxxtypes](高级特性之自定义选项)
 * [add_cflags](高级特性之自定义选项)
 * [add_cxflags](高级特性之自定义选项)
 * [add_cxxflags](高级特性之自定义选项)
 * [add_ldflags](高级特性之自定义选项)
 * [add_vectorexts](高级特性之自定义选项)
 * [add_defines](高级特性之自定义选项)
 * [add_defines_if_ok](高级特性之自定义选项)
 * [add_defines_h_if_ok](高级特性之自定义选项)
 * [add_undefines](高级特性之自定义选项)
 * [add_undefines_if_ok](高级特性之自定义选项)
 * [add_undefines_h_if_ok](高级特性之自定义选项)

task任务api
 * [set_menu](高级特性之自定义task任务)
 * [set_category](高级特性之自定义task任务)
 * [on_run](高级特性之自定义task任务)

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