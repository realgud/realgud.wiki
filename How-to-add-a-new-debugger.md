Here are the steps to add a new debugger.

##### Table of Contents

* [Prerequisites](#prereqs)
* [Fork code](#clone)
  * [Check Forked Code](#check-clone)
* [Change Debugger Files](#change-files)
  * [Separate Language?](#check-lang)
  * [Modify Code](#change-code)
  * [Special Customizations to Pay Attention To](#customize)
  * [Customize init.el](#init.el)
  * [Adjust Build Boilerplate](#automess)
  * [Add Debugger to List of Debuggers](#add-to-list)
* [Test](#test)
* [Share back!](#share)

<a name="prereqs"/>

## Do I have the prerequisites? ##

If you want *realgud* to track source location when the debugger is paused for input, it needs to know:

1. when the program is stopped for input
1. the source code location is it is stopped at 

*realgud* uses regular expressions to parse output strings to pick out information. These regular expressions are defined in an initialization file called *init.el*; this is located below a directory with the debugger name. 
For example, for the lldb debugger under the github project realgud-lldb, the initialization file with the regular expression definitions is `realgud-lldb/lldb/init.el`.

Continuing to use *lldb* as an example debugger, when that debugger is stopped for input, its prompt starts on a new line. It's prompt looks like 

```
(lldb)
```

Other debuggers however can vary the prompt a bit more. For the bash debugger prompts can look similar to one of the lines below:
```
bashdb<(1)>
bashdb<10>
bashdb<<2>>
```

Somewhere before that prompt, you should see a line that describes where the program is stopped. That usually includes a file name and a line number. There might also be a column number. I supposed a byte offset from the beginning of the file will do as well. For *bashdb*, this might take the form of something like:

```
(/etc/init.d/apparmor:35):
```

<a name="clone"/>

## Clone a similar realgud-related code ##

We are going to use as a template the realgud-lldb code, and the new debugger I am going add is one for maxima.

To clone the code: `git clone git://github.com/realgud/realgud-lldb.git realgud-maxima`.

<a name="check-clone"/>

### Make sure realgud and forked code works ###

See install instructions to see that it works. You don't actually have to install the code to develop from it, but you should make sure that it works. `realgud` uses a couple of other packages; so those emacs packages have to be installed.

But `realgud` does not have to be installed per se. I generally run the code directly from the development directory.

<a name="change-files"/>

## Modify Debugger Files ##

* Under the directory you cloned, e.g. `realgud-lldb`, will be a directory with the suffix, e.g. `lldb`. Change that to your new name, e.g. `maxima`. 
* There will also be a elisp _file_ with the `.el` suffix the same name as the directory. e.g. `realgud-lldb.el` Change that as well.
* There may be some tests in the `tests` directory that have the old debugger name in them. Change those files as well.

For concreteness, in the example below I will use the Maxima debugger *maxima* copied from lldb debugger *lldb*:

    $ OLD_NAME=lldb
    $ NEW_NAME=maxima
    $ git clone git://github.com/realgud/realgud-${OLD_NAME}.git realgud-$NEW_NAME
    $ cd realgud-$NEW_NAME
    $ git mv $OLD_NAME $NEW_NAME
    $ git mv realgud-${OLD_NAME}.el realgud-${NEW_NAME}.el 
    $ git mv ${NEW_NAME}/${OLD_NAME}.el $NEW_NAME/${NEW_NAME}.el
    $ git mv test/test-regexp-${OLD_NAME}.el test/test-regexp-${NEW_NAME}.el

Above I copied from *lldb*, but if there is another debugger that is similar to your new one, you might want to use that one instead. If not but there is another supported debugger for the same programming language, that might also be a good starting point. If there's not a debugger for the same programming language but a *similar* programming language, I'd suggest using that. For example, C and C++ are similar.

Sine we are copying from lldb, and that debugs C programs, you will find in `test/lldb` some C files. You will want to change those examples.

**Note:** Every file in the debugger you should be able to *eval* inside Emacs and it will pull in other files that it needs.

<a name="check-lang"/>

### Separate Programming Language from Debugger? ###

If there are several debuggers for a programming language you might want to split out programming language things from debugger-specific things. This is done in `emacs-dbgr/realgud/lang`.

<a name="change-code"/>

### Modify contents of the Elisp files ###

In the example above, the new debugger I was using is *maxima* and I copied from the *lldb* debugger project. So let's continue with that.

In the files just copied, [Change all occurrences](http://stackoverflow.com/questions/270930/using-emacs-to-recursively-find-and-replace-in-text-files-not-already-open) of 'lldb' to 'maxima' (inside GNU Emacs of course).

<a name="customize"/>

### Special Customizations to Pay Attention To ###

The file `init.el` has regular expressions that are specific to debugger output. When a comint process sees one of these strings, some action may trigger. For example, when it sees a source location, it my cause that source to appear in another Emacs window. Therefore, by far this is the most important file to pay attention to. There is a special section for file *init.el* below.

In `core.el` there is a `-parse-cmd-args` function that is used to build a command line to invoke the debugger. What's tricky here is that we have to separate options that might be for the debugger from those that might be for the program. And we need to pick out the script name.

<a name="init.el"/>

### Customize file `init.el`

Most of `init.el` are regular expressions for matching output. The regular expressions are stored in a buffer-local variable called realgud-*xxx*-pat-hash where *xxx* is the name of the debugger. For example, for *lldb*, the variable name is *realgud-lldb-pat-hash*. In that has specific regular expressions for various kinds of things are accessed via as keys in that hash.

One can start with a minimal number of definitions and add more, the two most critical are:

* loc &mdash; a regular expression that describes a location where the debugger is stopped
* prompt &mdash; regular expression that describes a command prompt

See the comments in an existing `init.el` file for more keys and what they control.

An interactive way that I use to test regular expressions is to go in the `*scratch*` buffer and use the 
`string-match` function. For example to test the maxima prompt, I would evaluate: 

```
(string-match "^(%i[0-9]+) " "(%i1) ")
```

But having put in the mental effort to come up with these kinds of example, one should capture this in a test that 
gets run regularly.

Their is generally test program just for the regular expressions. This is done in directory `tests`. For debugger *maxima* this file would be called `/test/test-regexp-maxima.el`.

The simple test framework `test-simple` allows you to evaluate the buffer inside to run the buffer as well as run it in a batch emacs. And you can evaluate pieces via *eval-last-expression* inside the file as well as inside Emacs's `**scratch**` buffer. I sometimes use the scratch buffer to set up variables.

<a name="automess"/>

### Adjust Build Boilerplate: *configure* and *Makefile* ###

Have *configure.ac* create a *Makefile* for your new debugger directory.
Here is an example of a diff of old and new lines
```
		 realgud/debugger/bashdb/Makefile \
		 realgud/debugger/gdb/Makefile \
 +		 realgud/debugger/ghci/Makefile \
		 realgud/debugger/gub/Makefile \
```
I keep these lines in in alphabetical order.

In *realgud/debugger/Makefile.am* add your debugger to the *SUBDIRS* Makefile variable. Here is an example of a diff of old and new lines:
```
 - SUBDIRS = bashdb gdb gub kshdb pdb perldb pydb pydbgr rdebug remake \
 + SUBDIRS = bashdb gdb gub ghci kshdb pdb perldb pydb pydbgr rdebug remake \
```

Recreate a configure script using the *autoreconf* command, and then gen a newly-generated Makefile created for your new debugger directory:

```console
    $ autoreconf -i
    $ ./configure
    checking for a BSD-compatible install... /usr/bin/install -c
    checking whether build environment is sane... yes
    ...
    checking for emacs... /usr/local/bin/emacs
    checking where .elc files should go... /usr/local/share/emacs/site-lisp
    checking that generated files are newer than configure... done
    configure: creating ./config.status
    config.status: creating Makefile
    config.status: creating realgud/Makefile
    ...
    config.status: creating realgud/debugger/ghci/Makefile
    ...
```

<a name="add-to-list"/>

### Add Debugger to List of Debuggers ###

Add the new debugger path name to *realgud.el*, and adjust the
comment in that file to include the new debugger.

<a name="test"/>

## Test ##

Some may say that this step is out of order and that you should have writing the tests in conjunction with or even *before* you were modifying the code. 

Either way, writing tests can save you time and hassle. And this is just as true in working with GNU Emacs Lisp as it would be in any other programming language. 

Furthermore, that for the most part you can just cut and paste existing tests that I have written for some other debugger.

<a name="share"/>

## Share back!  ##

After everything works, if you have a github account please send back merge request. Maybe you'll just have better tests than the existing ones. That's cool too! 

For a new debugger, Melpa packaging may need adjusting for the new files. See
melpa/recipes/realgud . Finally the wiki entry [[Debuggers Supported]] will need updating for the new debugger.
