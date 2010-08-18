Underneath, the rdebug Emacs interface I just showed you uses the "Grand Unified Debugger", or gud.el. But GUD has a number of issues that I kept running into. So I am rewriting the Emacs debugger interface from scratch. It accomodates the Ruby debuggers I'm involved with as well as a number of other debuggers.

Shown [[here|http://wiki.github.com/rocky/emacs-dbgr/how-to-install]] is the link which describes how to install the Emacs code.

To load the Emacs code after the Emacs package has been installed:

`M-x load-library dbgr`

There are now several commands that have been added that all start `dbgr-`, such as `dbgr-rdebug`. There also are a few commands to invoke some of the debuggers which don't start `dbgr-`.

For demonstration, I'll use a new [[Ruby 1.9 debugger|http://github.com/rocky/rbdbgr]] that I've been working on. However the operation for the other debuggers is the same. To debug a Ruby program from the start, you can use the command `rbdbgr`

`M-x rbdbgr gcd.rb 3 5`

For the invocation that is suggested, the rbdbgr command searches the invocation history and that is what is going on here.

I now have two windows, a debugger command window on top and the source-code window on bottom. The window layout here is not as advanced as it is in the custom interface for rdebug. As before, there is an arrow in the fringe area of the source-code window to show you the statement you are about to run. 

`step+`

Notice, in contrast to the rdebug interface, that the fringe arrow at the previous location has now faded a little bit. A "step over", or "next"

`next`

and you see three levels of shading in the command window. That is also true in the source-code window. To see this, I type Meta-up arrow which adjusts the positions in both windows to the previous spots. And Meta-down arrow goes the other direction. [repeat] up ... down.

