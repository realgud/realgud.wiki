This page describes how to use realgud with the Python pdb and ipdb debuggers.
 
Please consider sharing what you know/learn about using realgud with pdb/ipdb.  Note that these are the hardest debuggers to support!  Many hands make for light work.

# Notes pertaining to both pdb and ipdb
This section uses "pdb" for the examples.  To use ipdb, replace "pdb" with "ipdb".

## Setting breakpoints within a submodule

There are several ways to set breakpoints within a module during debugging.  

```python
## Sample project ##

# main.py
from module import hello

hello("Alice")
hello("Bob")

# module.py
def hello(name):
    # import pdb; pdb.set_trace()
    print("Hello, " + name)

```

Start realgud with `M-x realgub:pdb` and enable the debugger with `python -m pdb /path/to/main.py`.  Control of the debugger will be within `main.py` in a buffer called `*pdb main.py shell*`.

### Set a break point using pdb statments
realgud respects calls to `pdb.set_trace()` within the source code.  In the sample project, were the `pdb.set_trace()` line uncommented, realgud would stop execution before the `print("Hello, " + name)` line as expected.

### Set a break point using the pdb interpreter 
realgud respects calls from the pdb interpreter.  Calling `break module:5` (or `b module:5`) will set a break point before `print("Hello, " + name)`.

```
  1  	# main.py
  2  	
  3  ->	from module import hello
  4  	
  5  	hello("Alice")
  6  	hello("Bob")
[EOF]
> c:\projects\test\main.py(3)<module>()
-> from module import hello
(Pdb) b module:5
```


### Set a break point using realgud shortkey-mode
realgud "shortkey-mode" can be enabled for a module by attaching the active command buffer:

1. Call `M-x realgud:attach-cmd-buffer` inside the `module.py` buffer
2. Provide the command buffer `*pdb main.py shell*` (this can be `<tab>` completed)

Once the command buffer has been attached, `b` can be used to set a break point.

# pdb

By default there is no `pdb` executable you can invoke at the outset although some packages for some OS distributions (e.g. GNU/Linux) do provide such a script. If you don't have such a script available you can write a POSIX shell script like this: 

```
#!/bin/sh
python -m pdb $@
```

or you can in response to 

```
Run pdb like this (pdb ...) 
```

enter `python -m pdb ...`. This will also help with virtual envs (see below).

## Virtual Environments

If you use a virtual Python environment like [_pyenv_](https://github.com/pyenv/pyenv), [_virtualenv_](https://virtualenv.pypa.io/en/stable/) or an [_Anaconda environment_](https://conda.io/docs/user-guide/tasks/manage-environments.html), it is necessary to ensure that the Python file in Emacs is running with the same environment settings that you want to run Python with. For example, one might run `pyvenv-workon` to select the environment to work on. Then from within the file's buffer, run: `realgud:pdb`, which
prompts for a command `Run pdb like this (pdb ...):`. Here you must alter the default to become:

```
python -m pdb myscript.py
```

That is, the user must explicitly call the pdb module using `python` plus the `-m`
flag (for _module_); forcing it to be run using the current environment's
python version, which then itself knows about pdb. Otherwise it totally
neglects other OS environment variables, and goes straight for the system
installation of python, e.g. in `usr/bin/`.

If you find yourself always wanting to run `python -m pdb` to invoke _pdb_, you can customize the Emacs variable name `realgud:pdb-command-name` so that it defaults to `python -m pdb`. 

# ipdb

Make sure if you use a virtual Python environment like _pyenv_ or _virtualenv_ that the Emacs is running with the same environment settings that you want to run Python with. Since _ipdb_ and _pdb_ are virtually the same debugger with small changes, see also [pdb](#pdb).

When invoking `M-x realgud:ipdb` RealGUD will ask you how to invoke the interpreter with the following prompt:

```
Run ipdb (like this): ipdb <path_to_python_file>
```

However, note that `ipdb` is not technically a standard binary provided by IPython, so entering `ipdb <path_to_python_file` will **not** work.  We must use Python to load the `ipdb` module.  

Modify the default prompt to read:

```
Run ipdb (like this): python -m ipdb <path_to_python_file>
```

Another good solution is to define a script called `ipdb` that invokes the debugger as:

```
#!/bin/bash
ipython -c "%run -d $@"
```

The script above should be in `PATH` so that you can invoke it directly as `ipdb <path_to_python_file>` from RealGUD.

Some users may also find it useful to combine `RealGUD:ipdb` with the functionality provided by [isend-mode](https://github.com/ffevotte/isend-mode.el). `isend-mode` allows one to attach any buffer to any other buffer running an interpreter so that you can select a code region on the former and then press `C-RET` to "send it" to (evaluate it on) the latter. Together, this allows for quick contextual code evaluation anywhere in a program.

## Removing ANSI color escape sequences

Sometimes in certain emacs environments, `ipdb` will display ANSI escape sequences in the command prompt like this:

    (running realgud:ipdb): [6n[Jipdb> [6D[6C[6D[J[6n[Jipdb> [6D[6C

One solution is to create modify the above script to ANSI controls. Here is the above bash script modified:

    #!/bin/bash
    ipython --simple-prompt -i -c "%run -d $@"

Then in emacs when running realgud:ipdb, when asked what command to use, just switch out ipdb with whatever you name the executable file.

On OS X you will need the following package though: https://github.com/purcell/exec-path-from-shell