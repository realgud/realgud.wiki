pdb is has the fewest capabilities of the various debuggers. Also it is the hardest to support by realgud and thus the worst supported. (But feel free to work on this to beef it up if you can.)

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
