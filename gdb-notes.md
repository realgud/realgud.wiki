To invoke `M-x realgud:gdb`. Remember `M-x gdb` will invoke the *another* Emacs package, *gdb-mi*. 

Recall that gdb can attach to an existing running process using its `-p` flag. If this is what you want to do, you can supply that as in the invocation string given to *realgud:gdb*. For example

``` 
   # in a shell
   $ my-gdb-debuggable-command arg1, arg2 ... 

   # in emacs 
   M-x realgud:gdb
   Run gdb (like this): gdb -p <running-process-id>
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

After this, you'll start to see slightly funny additional output in the command buffer such as this: 

```
Z^Z/home/janne/dev/gdb/test.cpp:14:125:beg:0x400501
(gdb)
^Z^Z/home/janne/dev/gdb/test.cpp:13:88:beg:0x400518
```

There is also the *gdb* command `show annotate` to see the what the current annotation value is.
