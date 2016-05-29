When invoking `M-x realgud:ipdb` RealGUD will ask you how to invoke the interpreter with the following prompt:

```
Run ipdb (like this): ipdb <path_to_python_file>
```

However, note that `ipdb` is not technically a standard binary provided by IPython, so entering `ipdb <path_to_python_file` will **not** work. A good solution is to define a script called `ipdb` that invokes the debugger as:

```
#!/bin/bash
ipython -c "%run -d $@"
```

The script above should be in `PATH` so that you can invoke it directly as `ipdb <path_to_python_file>` from RealGUD.

Some users may also find it useful to combine `RealGUD:ipdb` with the functionality provided by [isend-mode](https://github.com/ffevotte/isend-mode.el). `isend-mode` allows one to attach any buffer to any other buffer running an interpreter so that you can select a code region on the former and then press `C-RET` to "send it" to (evaluate it on) the latter. Together, this allows for quick contextual code evaluation anywhere in a program.
