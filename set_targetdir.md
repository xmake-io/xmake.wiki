设置目标文件（*.a/so/exe/dll等）的输出目录，一般情况下，不需要设置， 输出在build目录下

而build的目录可以在工程配置的时候，手动修改：

```bash
xmake f -o /tmp/build
```

修改成/tmp/build后，目标文件默认输出到/tmp/build下面

如果显示设置了set_targetdir， 那么优先选择set_targetdir指定的目录为目标文件的输出目录，而其他对象文件依然输出到/tmp/build目录下。