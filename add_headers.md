安装指定的头文件到build目录，如果设置了：[set_headerdir](set_headerdir)， 则输出到指定目录。

安装规则的语法跟add_files类似，例如：

```lua   
    -- 安装tbox目录下所有的头文件（忽略impl目录下的文件），并且按()指定部分作为相对路径，进行安装
    add_headers("../(tbox/**.h)|**/impl/**.h")
```

安装后的结果如下：

```
./build/
└── tbox
    ├── algorithm
    │   ├── algorithm.h
    │   ├── binary_find.h
    │   ├── binary_find_if.h
    │   ├── bubble_sort.h
    │   ├── count.h
    │   ├── count_if.h
    │   ├── distance.h
    │   ├── find.h
    │   ├── find_if.h
    │   ├── for.h
    │   ├── for_if.h
    │   ├── heap_sort.h
    │   ├── insert_sort.h
    │   ├── predicate.h
    │   ├── prefix.h
    │   ├── quick_sort.h
    │   ├── remove.h
    │   ├── remove_first.h
    │   ├── remove_first_if.h
    │   ├── remove_if.h
    │   ├── rfind.h
    │   ├── rfind_if.h
    │   ├── rfor.h
    │   ├── rfor_if.h
    │   ├── rwalk.h
    │   ├── sort.h
    │   └── walk.h
    ├── asio
    │   ├── aice.h
    │   ├── aico.h
    │   ├── aicp.h
    │   ├── aioe.h
    │   ├── aioo.h
    │   ├── aiop.h
    │   ├── asio.h
    │   ├── dns.h
    │   ├── http.h
    │   ├── prefix.h
    │   └── ssl.h
    ├── charset
    │   ├── charset.h
    │   └── prefix.h
    ├── config.h
    ├── container
    │   ├── bloom_filter.h
    │   ├── circle_queue.h
    │   ├── container.h
    │   ├── element
    │   │   ├── hash.h
    │   │   └── prefix.h
    │   ├── element.h
    │   ├── hash_map.h
    │   ├── hash_set.h
    │   ├── heap.h
    │   ├── iterator
    │   │   └── prefix.h
    │   ├── iterator.h
    │   ├── list.h
    │   ├── list_entry.h
    │   ├── prefix.h
    │   ├── priority_queue.h
    │   ├── queue.h
    │   ├── single_list.h
    │   ├── single_list_entry.h
    │   ├── stack.h
    │   └── vector.h
    ├── database
    │   ├── database.h
    │   ├── prefix.h
    │   ├── sql.h
    │   └── value.h
    ├── libc
    │   ├── libc.h
    │   ├── misc
    │   │   ├── ctype.h
    │   │   ├── limits.h
    │   │   ├── misc.h
    │   │   ├── prefix.h
    │   │   ├── setjmp.h
    │   │   ├── signal.h
    │   │   ├── stdarg.h
    │   │   └── time
    │   │       ├── prefix.h
    │   │       ├── time.h
    │   │       └── type.h
    │   ├── prefix.h
    │   ├── stdio
    │   │   ├── prefix.h
    │   │   ├── printf_object.h
    │   │   └── stdio.h
    │   ├── stdlib
    │   │   ├── prefix.h
    │   │   └── stdlib.h
    │   └── string
    │       ├── prefix.h
    │       └── string.h
    ├── libm
    │   ├── ceil.h
    │   ├── fabs.h
    │   ├── floor.h
    │   ├── inf.h
    │   ├── libm.h
    │   ├── maf.h
    │   ├── math.h
    │   ├── mif.h
    │   ├── nan.h
    │   ├── pi.h
    │   ├── prefix.h
    │   └── round.h
    ├── math
    │   ├── fixed.h
    │   ├── fixed16.h
    │   ├── fixed30.h
    │   ├── fixed6.h
    │   ├── impl
    │   │   ├── fixed16_arm.h
    │   │   ├── fixed30_arm.h
    │   │   ├── prefix.h
    │   │   └── random.h
    │   ├── int32.h
    │   ├── math.h
    │   ├── prefix.h
    │   └── random.h
    ├── memory
    │   ├── allocator.h
    │   ├── buffer.h
    │   ├── fixed_pool.h
    │   ├── large_pool.h
    │   ├── memory.h
    │   ├── pool.h
    │   ├── prefix.h
    │   ├── queue_buffer.h
    │   ├── small_pool.h
    │   ├── static_buffer.h
    │   ├── static_pool.h
    │   └── string_pool.h
    ├── network
    │   ├── cookies.h
    │   ├── dns
    │   │   ├── cache.h
    │   │   ├── dns.h
    │   │   ├── looker.h
    │   │   ├── prefix.h
    │   │   └── server.h
    │   ├── http.h
    │   ├── hwaddr.h
    │   ├── ipaddr.h
    │   ├── ipv4.h
    │   ├── ipv6.h
    │   ├── network.h
    │   ├── prefix.h
    │   ├── ssl.h
    │   └── url.h
    ├── object
    │   ├── array.h
    │   ├── boolean.h
    │   ├── data.h
    │   ├── date.h
    │   ├── dictionary.h
    │   ├── null.h
    │   ├── number.h
    │   ├── object.h
    │   ├── prefix.h
    │   └── string.h
    ├── platform
    │   ├── android
    │   │   ├── android.h
    │   │   └── prefix.h
    │   ├── arch
    │   │   ├── arm
    │   │   │   ├── atomic.h
    │   │   │   ├── frame.h
    │   │   │   └── prefix.h
    │   │   ├── atomic.h
    │   │   ├── barrier.h
    │   │   ├── frame.h
    │   │   ├── prefix.h
    │   │   ├── x64
    │   │   │   ├── atomic.h
    │   │   │   ├── barrier.h
    │   │   │   ├── frame.h
    │   │   │   └── prefix.h
    │   │   └── x86
    │   │       ├── atomic.h
    │   │       ├── barrier.h
    │   │       ├── frame.h
    │   │       └── prefix.h
    │   ├── atomic.h
    │   ├── atomic64.h
    │   ├── backtrace.h
    │   ├── barrier.h
    │   ├── cache_time.h
    │   ├── compiler
    │   │   ├── gcc
    │   │   │   ├── atomic.h
    │   │   │   ├── atomic64.h
    │   │   │   ├── barrier.h
    │   │   │   └── prefix.h
    │   │   └── prefix.h
    │   ├── directory.h
    │   ├── dns.h
    │   ├── dynamic.h
    │   ├── environment.h
    │   ├── event.h
    │   ├── exception.h
    │   ├── file.h
    │   ├── hostname.h
    │   ├── ifaddrs.h
    │   ├── libc
    │   │   ├── exception.h
    │   │   └── prefix.h
    │   ├── linux
    │   │   └── prefix.h
    │   ├── ltimer.h
    │   ├── mach
    │   │   ├── barrier.h
    │   │   ├── ios
    │   │   │   └── prefix.h
    │   │   ├── mac
    │   │   │   └── prefix.h
    │   │   └── prefix.h
    │   ├── memory.h
    │   ├── mutex.h
    │   ├── page.h
    │   ├── path.h
    │   ├── platform.h
    │   ├── posix
    │   │   ├── prefix.h
    │   │   └── sockaddr.h
    │   ├── prefix.h
    │   ├── print.h
    │   ├── process.h
    │   ├── processor.h
    │   ├── sched.h
    │   ├── semaphore.h
    │   ├── socket.h
    │   ├── spinlock.h
    │   ├── systemv
    │   │   └── prefix.h
    │   ├── thread.h
    │   ├── thread_pool.h
    │   ├── thread_store.h
    │   ├── time.h
    │   ├── timer.h
    │   ├── unix
    │   │   ├── prefix.h
    │   │   └── syscall.h
    │   └── windows
    │       ├── atomic.h
    │       ├── atomic64.h
    │       ├── barrier.h
    │       ├── exception.h
    │       ├── interface
    │       │   ├── dbghelp.h
    │       │   ├── interface.h
    │       │   ├── iphlpapi.h
    │       │   ├── kernel32.h
    │       │   ├── mswsock.h
    │       │   ├── prefix.h
    │       │   ├── shell32.h
    │       │   ├── user32.h
    │       │   └── ws2_32.h
    │       ├── ntstatus.h
    │       ├── prefix.h
    │       └── socket_pool.h
    ├── prefix
    │   ├── abort.h
    │   ├── arch.h
    │   ├── asm
    │   │   ├── arm
    │   │   │   ├── prefix.S
    │   │   │   └── prefix.h
    │   │   ├── asm.h
    │   │   ├── cache.h
    │   │   ├── prefix.S
    │   │   └── prefix.h
    │   ├── asm.h
    │   ├── assembler.h
    │   ├── assert.h
    │   ├── check.h
    │   ├── compiler.h
    │   ├── config.h
    │   ├── cpu.h
    │   ├── endian.h
    │   ├── keyword.h
    │   ├── limits.h
    │   ├── malloc.h
    │   ├── packed.h
    │   ├── prefix.h
    │   ├── state.h
    │   ├── trace.h
    │   ├── type.h
    │   ├── utils.h
    │   └── version.h
    ├── prefix.h
    ├── stream
    │   ├── async_stream.h
    │   ├── async_transfer.h
    │   ├── filter.h
    │   ├── prefix.h
    │   ├── static_stream.h
    │   ├── stream.h
    │   ├── transfer.h
    │   └── transfer_pool.h
    ├── string
    │   ├── prefix.h
    │   ├── static_string.h
    │   └── string.h
    ├── tbox.config.h
    ├── tbox.h
    ├── utils
    │   ├── adler32.h
    │   ├── base32.h
    │   ├── base64.h
    │   ├── bits.h
    │   ├── crc.h
    │   ├── dump.h
    │   ├── impl
    │   │   ├── bits_arm.h
    │   │   ├── bits_gcc.h
    │   │   ├── bits_sh4.h
    │   │   ├── bits_x86.h
    │   │   ├── crc_arm.h
    │   │   └── prefix.h
    │   ├── lock_profiler.h
    │   ├── md5.h
    │   ├── option.h
    │   ├── prefix.h
    │   ├── sha.h
    │   ├── singleton.h
    │   ├── trace.h
    │   ├── url.h
    │   ├── used.h
    │   └── utils.h
    ├── xml
    │   ├── node.h
    │   ├── prefix.h
    │   ├── reader.h
    │   ├── writer.h
    │   └── xml.h
    └── zip
        ├── gzip.h
        ├── lzsw.h
        ├── prefix.h
        ├── rlc.h
        ├── vlc
        │   └── prefix.h
        ├── vlc.h
        ├── zip.h
        ├── zlib.h
        └── zlibraw.h
```