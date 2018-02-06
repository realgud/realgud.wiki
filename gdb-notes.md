To invoke `M-x realgud:gdb`. Remember `M-x gdb` will invoke the *another* Emacs package, *gdb-mi*.

Gdb can attach to an existing running process using its `-p` flag. If this is what you want to do, you can supply that as in the invocation string given to *realgud:gdb* or use the command `realgud:gdb-pid`. For example

```
   # in a shell
   $ my-gdb-debuggable-command arg1, arg2 ...

   # in emacs
   M-x realgud:gdb-pid
   Enter the pid that gdb should attach to:
```


The *gdb* command `set annotate 1` has to be issued so that enough information is printed so that *realgud* can track positions.

```
(gdb) help set annotate
Set annotation_level.
0 == normal;     1 == fullname (for use when running under emacs)
2 == output annotated suitably for use by programs that control GDB.
```

This command is supposed to happen automatically. And when it does, you will see an extra `(gdb)` prompt:

```
(gdb) (gdb)
```

After this, you'll start to see slightly funny additional output in
the command buffer such as this:

```
Z^Z/home/janne/dev/gdb/test.cpp:14:125:beg:0x400501
(gdb)
^Z^Z/home/janne/dev/gdb/test.cpp:13:88:beg:0x400518
```

There is also the *gdb* command `show annotate` to see the what the current annotation value is.

realgud tracks source location lines by looking at _gdb_ output like the
above. It will also notice the location mentioned when you set a breakpoint,
from the gdb output that looks like:

```
Breakpoint 1, main (argc=1, argv=0x7fffffffe288) at ctest.c:80
```

When realgud sees a source-file location mentioned, it will edit that
buffer and put it into "short-key" mode, unless short-key mode has
been disabled.

One thing that has confused people is that when you first enter _gdb_
such as via `M-x realgud:gdb`, you might not see a source file
location tracked. And that is simply because there has been no _gdb_
output that indicates a source file file.

The command `realgud:cmdbuf-info-describe` will show you which files
that realgud has seen in the course of the run.
