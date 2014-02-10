* [Loading and Unloading realgud](#loading-unloading)
* [Supported Debuggers](#supported-debuggers)
* [History Ring](#history-ring)
* [Short-key mode](short-key mode)
* [Editor marks in source buffer](editor-marks)
* [Backtrace buffer](backtrace-buffer)

<a name="loading-unloading/>
## Loading and Unloading ##

To load the package:

```
  M-x load-library realgud
```

To unload the package
```
  M-x realgud-unload-features
```

And, of course, to reload do an unload followed by a load.

<a name="supported-debuggers">
## Supported Debuggers ##

Top-level debuggers

Debugger                     | Emacs invocation
---------------------------- | -----------------------
Ruby 1.9 trepanning debugger |  M-x realgud-trepan
Rubinius trepanning debugger |  M-x realgud-trepanx
Bash debugger                |  M-x dbr-bashdb
Z-shell debugger             |  M-x realgud-zshdb
Korn Shell debugger          |  M-x realgud-kshdb
Stock Python debugger        |  M-x pdb
Stock Perl debugger          |  M-x realgud-perl
Trepan Perl debugger         |  M-x realgud-trepanpl
Ruby-debug debugger          |  M-x realgud-rdebug
GNU Make debugger            |  M-x dbg-remake
Python pydbgr debugger       |  M-x realgud-pydbgr
GDB                          |  M-x realgud-gdb

Except for _gdb_, there are function aliases to the names without `realgud-1. For example:

    M-x trepan

You can also attach a debugger tracking mode to an existing comint shell.  Inside a shell buffer:

    M-x dbg-track-mode

You will be asked for the name of a buffer. Use one of the names above without `realgud-`. For example,
_trepan_.

For gdb, in order to track source automatically, inside gdb issue:

    set annotate 1

<a name="history-ring">
## History Ring ##

The debugger saves marks in a history ring at the places in source buffers that you have stopped at. To move around M-up and M-down in the debugger command buffer. (The command buffer is where you enter debugger commands which is attached to the debugger process. It is some sort of comint shell.

<a name="short-key mode">
## Short-key mode ##

There is a "short-key" mode which can be used in source buffers which allows single-keystroke commands, like "s" for step (into). And "n" for "next" or step through.

The short-key mode makes the source read only. To get out of short-key mode, you can use the _insert_ key. To get back in use `<Ctrl-insert>`.


<a name="editor-marks">
## Editor marks in source buffer ##

The editor uses marks in the source buffer. However if you edit the program and then restart the debugger you may need to clear these marks with

    M-x loc-change-clear-buffer

<a name="backtrace-buffer">
## Backtrace buffer ##

Recently I've been working on a backtrace buffer. To get that set up, issue from a debugger command window

    M-x realgud-backtrace-init
