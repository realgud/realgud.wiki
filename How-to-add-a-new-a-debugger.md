Here are the steps to add a new debugger. Although I won't take the lead adding debuggers that I don't use, I can help others.

Here are the steps to add a new debugger.

## Fork code ##

If you have a github account, there is a [button for forking the code](https://github.com/rocky/emacs-dbgr/fork_select). [Having a github account](https://github.com/signup/free) is probably the easiest approach. If you don't have a github account but use git, you can clone the code: `git clone git://github.com/rocky/emacs-dbgr.git`.

## Make sure forked code works

See install instructions to see that it works. You don't actually have to install the code to develop from it, but you should make sure that it works. `emacs-dbgr` uses a couple of other packages; so those emacs packages have to be installed.

But `emacs-dbgr` does not have to be installed per se. I generally run the code directly from the development directory.

## Add new directory for your debugger can copy files into that

Add a directory under `emacs-dbgr/realgud/debugger`. For concreteness I'll use the Haskell debugger *ghci*.

    $ mkdir emacs-dbgr/realgud/debugger/ghci
    $ cd emacs-dbgr/realgud/debugger/ghci
    $ cp ../trepan/*.el ../trepan/Makefile.am .

Add these files into git:

    $ git add *

Above I copied from *trepan*, but if there is another debugger that is similar to the your new one or use the same programming language, you might want to use that one instead.

## Separate Programming Language from Debugger? ##

If there are several debuggers for a programming language you might want to split out programming language things from debugger-specific things. This is done in `emacs-dbgr/realgud/lang`.

## Modify that code ##

In the example above, for the new debugger I was using *ghci* and copying from the *trepan* debugger. So let's continue with that.

In the files just copied, [Change all occurances](http://stackoverflow.com/questions/270930/using-emacs-to-recursively-find-and-replace-in-text-files-not-already-open) of 'trepan' to 'ghci' (inside GNU Emacs of course).

Since we are coping from a Ruby debugger and your debugger might not be for the Ruby Programming language, you should seach for occurances of "Ruby" (or "ruby" and change that code accordingly.

**Note:** Every file in the debugger you should be able to eval inside Emacs and it will pull in other files that it needs.

### Special customization to pay attention to

The file `init.el` has regular expressions that are specific to debugger output. When a comint process sees one of these strings some action may trigger such as to show that source in another window. So by far this is the most important file to pay attention to. There is a special section for init.el below

In `core.el` there is a `-parse-cmd-args` function that is used to bulid a command line to invoke the debugger. What's tricky here is that we have to separate options that might be for the debugger from those that might be for the program. And we need to pick out the script name.

### Customizing file `init.el`

Most of `init.el` are regular expressions for matching output. The way I test a new debugger against this regular expression is by writing a test program for the regular expressions. This is done in directory `tests`. For debugger *ghci* copying again from an existing test for *trepan*:

   $ cd emacs-dbgr/test
   $ cp test-regexp-trepan.el test-regexp-ghci.el

And as before change occurances of *trepan* to *ghci*, and perhaps Ruby to your programming language. You can evaluate the test inside emacs to see that it works. You can also evaluate expressions via *eval-last-expression*. Sometimes I work inside the *\*scratch\** buffer to set up variables and test regular expressions.

## Add new debugger to the existing list

Add the new debugger path name to *realgud.el*

## Share back..  ##

After everything works, if you have a github account please send back merge request.
