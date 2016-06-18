如果想在xmake.lua文件里面调用一些系统接口，或者需要更灵活的功能，可以使用import导入相关的模块，目前支持的模块有：

1. local os = import("os")

   系统模块，用于调用一些系统接口，例如文件操作、目录操作等等

2. local path = import("path")

   操作路径的一些接口，例如相对路径、绝对路径的转换、获取路径名、目录名、扩展名等等

3. local utils = import("utils")

   实用工具模块，例如dump整个对象信息等等

4. local string = import("string")

   字符串模块，用于字符串操作

5. local project = import("project")

   工程模块，用于获取一些当前工程信息，例如：平台、架构、编译模式、工程目录、建立目录等等