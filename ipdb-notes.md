Make sure if you use a virtual Python environment like _pyenv_ or _virtualenv_ that the Emacs is running with the same environment settings that you want to run Python with. Since _ipdb_ and _pdb_ are virtually the same debugger with small changes, see also [[pdb-notes]].

When invoking `M-x realgud:ipdb` RealGUD will ask you how to invoke the interpreter with the following prompt:

```
Run ipdb (like this): ipdb <path_to_python_file>
```

However, note that `ipdb` is not technically a standard binary provided by IPython, so entering `ipdb <path_to_python_file` will **not** work.  We must use Python to load the `ipdb` module.  Modify the default prompt to read:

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