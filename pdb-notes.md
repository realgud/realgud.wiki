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

enter `python -m pdb ...`

Also make sure if you use a virtual Python environment like [_pyenv_](https://github.com/pyenv/pyenv) or [_virtualenv_](https://virtualenv.pypa.io/en/stable/) that the Emacs is running with the same environment settings that you want to run Python with. 

