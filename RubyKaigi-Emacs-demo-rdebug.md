## What is this? 
The following is a rough transcript of the [[first part of a short video presentation|emacs-rdebug.ogv]] at Ruby Kaigi 2010

## Transcript
There are a number of Emacs debugger interfaces for Ruby. I'll mention couple of them that in my biased opinion are the best.

The first works only for the debugger ruby-debug. I think it is the most sophisticated. Unless you are using a Gentoo Linux distribution, you will have to install this from the source. Installation instructions are [[here|http://bashdb.sf.net/ruby-debug/rdebug-emacs.html#Installation]].

To load the Emacs code after the Emacs package has been installed: `M-x load-library rdebug`

And now I have a command called "rdebug". I will use that to debug a sample program from the beginning. `M-x rdebug`
 
There is another Emacs rdebug Lisp command that comes in the Debian distribution under the package name *emacs-goodies*. You know you have the right one if you see `--emacs` in the prompt. 

`M-x rdebug --emacs 3 gcd.rb 3 5`

The top-most panel of windows is split between the debugger command line and local variables. The middle panel is split between the source code and output. There is an arrow in the fringe area of the source-code window to show you the statement you are about to run. 

Check out the Debugger menu and the Window Layout section of that. You will see alternative window formats such as `[Stack of windows]` or  `[Rocky II]`

To refresh the display `frame 0`

Let me step a statement and you will see the location in both the source code and the call stack windows updated. Right now we are at line 4 in file gcd.rb  

`step`

Note that the call-stack windows show that we are now at line 18 and  the source code fringe arrow has been updated.

Let me step over the entire line shown here using the command "next" and you will see that the values of "a" and "b" updated. Right now the values are nil.
