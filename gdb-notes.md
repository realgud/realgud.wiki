To invoke `M-x realgud-gdb`. Remember `M-x gdb` will invoke the *another* Emacs package, *gdb-mi*. 

The *gdb* command `set annotate 1` has to be issued so that enough information is printed so that *realgud* can track positions. When this happens automatically you will see an extra `(gdb)` prompt. 

After this you'll start to see slightly funny additional output in the command buffer such as this: 

```
Z^Z/home/janne/dev/gdb/test.cpp:14:125:beg:0x400501
(gdb)
^Z^Z/home/janne/dev/gdb/test.cpp:13:88:beg:0x400518
```

That extra information has to be there to tell the debugger where you are.