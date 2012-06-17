Features
========

* [Multiple Debug Sessions][Multiple Debug Sessions]
* [Attaching to an existing debugger session in a comint-shell][Attaching to an existing debugger session in a comint-shell]

Here I'll list things that are not found in the "Grand Unified Debugger" which comes with emacs

Multiple Debug Sessions
-----------------------

GUD uses global variables to store last position seen in a debugger. As a result you can only have one debug session going at a time. Perhaps some don't find this a limitation. But then, those are probably the people who aren't bothered by having to edit only one file at a time such as you have to do in vim. 

Instead, we store debugger state inside the process buffer associated with the debugger. As a result, you can have several debugger sessions and various 


Attaching to an existing debugger session in a comint-shell
-----------------------------------------------------------



