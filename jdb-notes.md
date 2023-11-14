*realgud--jdb* support is experimental. That means it is flaky and largely untested.

To invoke `M-x realgud--jdb`. Remember `M-x jdb` will invoke *another*, different Emacs package, *gud*.

To get started, you'll need to set a breakpoint and then run the program. And in *jdb* this is done via the `stop in` and `run` commands. Here's an example:

```
M-x realgud--jdb
Run jdb (like this): jdb TestMe
Initializing jdb ...
> stop in TestMe.main
Deferring breakpoint TestMe.main.
It will be set after the class is loaded.
> run TestMe
Set uncaught java.lang.Throwable
Set deferred uncaught java.lang.Throwable
>
VM Started: Set deferred breakpoint TestMe.main

Breakpoint hit: "thread=main", TestMe.main(), line=7 bci=0
7        TestMe testMe = new TestMe();

main[1]
```

Alternatively, you can attach to an existing session. Here's an example for how to do that.

```
 $ java -cp . -Xdebug -Xrunjdwp:transport=dt_socket,server=y,address=6000 myJavaProgram.jar arg1 arg2
 # in Emacs now:
 M-x realgud--jdb
 Run jdb (like this): jdb -attach 6000
 Set uncaught java.lang.Throwable
   Set deferred uncaught java.lang.Throwable
   Initializing jdb ...
   >
   VM Started: No frames on the current call stack

   main[1] step
 ```

Classpath-to-filename resolution is handled via *gud*'s  *gud-jdb-find-source* function  which in turn uses variables *gud-jdb-use-classpath*, *gud-jdb-classpath*, and *gud-jdb-sourcepath*.


See also the [jdb manual](https://docs.oracle.com/javase/7/docs/technotes/tools/windows/jdb.html).
