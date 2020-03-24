When you run a debugger from a top-level `realgud` command, such as `M-x remake`, `realgud` needs a *command buffer* which is a kind of process buffer. `realgud` uses this process buffer to communicate commands to and get output from the debugger. For example if I run `M-x remake` I may be prompted

```
remake --debugger -f Makefile
```

and if I accept this the name of the buffer is called `*remake Makefile shell*.

The name of command buffer is based on the invocation. The buffer name starts and ends with `*` which indicates some sort of temporary buffer, or buffer with no external file path associated with it. The buffer name also ends in `shell* since this process buffer is also derived off of `shell-mode`.  The name after the leading `*` is the debugger name, here `remake`, and the next word is the name of the thing being debugged, or `Makefile`.

The first two lines of that buffer have some debugger process information. 



Continuing with the example above, the `*remake Makefile shell*` will contain initially: 

```
Current directory: /tmp/remake/doc/
Command: remake --debugger -f Makefile
Reading makefiles...
Updating makefiles...
-> (/tmp/remake/doc/Makefile:900)
Makefile: Makefile.in ../config.status
remake<0> 
```

The first line in the buffer is the current working directory. Where does that come from? It is simply the current working directory for what buffer you were in when you invoked the `remake` command inside GNU Emacs.

If you invoke the debugger command, e.g. `remake` from inside the thing you want debugged, generally this will be the right current directory. Likewise if you invoke this from a shell buffer and set the shell buffer to the rook of where you want to start, again the correct current directory will be set. 

Some programs like `remake` however have an additional switch like `-C` that allows the program to set the current working directory when started. 

With regards to a command-buffers's current working direcotry, there one additional detail to pay attention to: when the command buffer is *reused*.

Often whagt happes is that you may find yourself running the debugger on a given program over and over again, even if the debugger has a "restart" or "run" command to do this without leaving the existing session.

When this happens, rather than create fresh new buffers for each invocation, `realgud uses` the last one if there is one that matches the name it created automatically. That makes it easier to look at past history or find breakpoints settings that you may want to reissue.

When a buffer is reused, it keeps the current working directory of what it had before. There are occasions where that's not what you want: in particular, if the working directory wasn't set right the last time.

When that happens, the simplest thing to do is to delete the process/command buffer that has the wrong working directory and start again. There's probably an elisp function that will change the working directory if that's what you'd prefer to do instead.