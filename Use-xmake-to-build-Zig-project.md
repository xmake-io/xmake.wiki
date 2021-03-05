
## Create an empty project

```console
$ xmake create -l zig -t console test
```

xmake.lua content:

```lua
target("test")
     set_kind("binary")
     add_files("src/*.zig")
```

## Build zig project

We only need run the following command:

```console
$ xmake
```

## Pull zig toolchain automatically

We can download zig toolchain and use it to build zig project automatically if there is not zig on our machine.

```lua
add_requires("zig 0.7.x")

target("test")
    set_kind("binary")
    add_files("src/*.zig")
    set_toolchains("@zig")
```

then run

```console
$ xmake
note: try installing these packages (pass -y to skip confirm)?
in xmake-repo:
  -> zig 0.7.1
please input: y (y/n)

  => download https://ziglang.org/download/0.7.1/zig-macos-x86_64-0.7.1.tar.xz .. ok
  => install zig 0.7.1 .. ok
[ 25%]: ccache compiling.release src/main.zig
[ 50%]: linking.release test
[100%]: build ok!
```

## Use `zig cc` to build c/c++ projects

We write a c++ project with xmake.lua first.

```lua
target("test")
    set_kind("binary")
    add_files("src/*.cpp")
```

then use xmake to switch to zig toolchain and build it.

```console
$ xmake f --toolchain=zig
$ xmake
```

## Use zig/xmake to do cross-compilation

We can build zig program for windows/x86 on macOS.

```console
$ xmake f --toolchain=zig -p windows -a x86
$ xmake
```

## View build verbose infomation

```console
$ xmake -v
[ 25%]: ccache compiling.release src/main.zig
zig build-obj -target x86_64-macos-gnu -O ReleaseFast --cache-dir build/.objs/test/macosx/x86_64/release/zi
g-cache -femit-bin=build/.objs/test/macosx/x86_64/release/src/main.zig.o src/main.zig
[ 50%]: linking.release test
zig build-exe -target x86_64-macos-gnu --strip -femit-bin=build/macosx/x86_64/release/test build/.objs/test
/macosx/x86_64/release/src/main.zig.o
[100%]: build ok!
```

## More examples

* [Zig Examples](https://github.com/xmake-io/xmake/tree/master/tests/projects/zig)
