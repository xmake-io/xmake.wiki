添加扩展指令优化选项，目前支持以下几种扩展指令集：

```lua
add_vectorexts("mmx")
add_vectorexts("sse", "sse2", "sse3", "ssse3")
add_vectorexts("avx", "avx2")
add_vectorexts("neon")
```

如果当前设置的指令集编译器不支持，xmake会自动忽略掉，所以不需要用户手动去判断维护，只需要将你需要的指令集全部设置上就行了。。