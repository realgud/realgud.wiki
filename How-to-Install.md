##### Table of Contents

* [From MELPA](#from-melpa)
* [From el-get](#from-el-get)
* [From Source Code](#from-source)
  * [Prerequisites](#prereqs)
  * [The easy way via github](#easy-via-github)
  * [The full instructions](#full-instructions)


<a name="from-melpa"/>
## From [MELPA](melpa.milkbox.net) ##

Install [MELPA](http://melpa.milkbox.net/#installing).

    M-x package-refresh
    M-x package-install realgud

<a name="from-el-get"/>

## From [el-get](http://www.emacswiki.org/emacs/el-get) ##

Install [el-get](https://github.com/dimitri/el-get). You may need *autom4te* which may need GNU *m4*, version 1.4 or greater. It has been reported that on OSX, an older version of *m4* sometimes is installed.

    M-x el-get-install realgud


<a name="from-source"/>
## From Source Code ##

<a name="prereqs"/>
### Prerequisites ###

* Emacs, of course. Version 23 or newer. (I prefer Emacs 24). If you are using Emacs 23 or an early Emacs 24, make sure to have
* [cl-lib](http://elpa.gnu.org/packages/cl-lib-0.2.el) installed.
* *git*
* *autoconf* and *autoreconf* to build the configure script. Usually *autoreconf* comes with an *autoconf* package
* GNU Make -- or, even better, [remake](http://bashdb.sf.net/remake).

<a name="easy-via-github"/>
### The easy way via github... ###

If you are feeling lucky, you can try running the install script from the github repository:

```bash
    $ bash < <( curl https://raw.github.com/rocky/emacs-dbgr/master/install-from-git.sh )
```

This installs the sources into the default shared emacs libraries as determined by autoconf's *configure* script. As such you may need root or sudo permission to put files there. See [[Install-shell-script]] for more information about the *install-from-git.sh* script

If you want to change add options to *configure* such as changing where to install the emacs code, see the full instructions below.

<a name="full-instructions"/>
### The full instructions... ###

This package uses some other emacs packages which must be installed first.
In particular:

* [emacs-test-simple](http://github.com/rocky/emacs-test-simple) for unit testing.
* [emacs-load-relative](http://github.com/rocky/emacs-load-relative) for internal program linking
* [emacs-loc-changes](http://github.com/rocky/emacs-loc-changes) for tracking line locations in a buffer
* list-utils

Installing each is the same process. The following script will clone (or update if already existing locally) each repository and attempt to build and install the package to the default __target__ location:

```bash
    #!/bin/bash
    target=/usr/local
    packages=(emacs-{test-simple,load-relative,loc-changes,dbgr})
    for pkg in "${packages[@]}"; do
      if [ ! -d $pkg ]; then
        echo "installing '${pkg}'.."
        git clone http://github.com/rocky/${pkg}.git && cd $pkg
      else
        echo "updating '${pkg}'.."
        cd $pkg && git pull
      fi
      [ $? != 0 ] && echo "error: git issues!" && exit 1
      sh ./autogen.sh
      [ $? != 0 ] && echo "error: configure issues!" && exit 1
      ./configure --prefix=$target
      make && make check && make install
      [ $? != 0 ] && echo "error: make issues" && exit 1
      cd - >/dev/null
    done
```

As with the one-step approach above `./configure` will install into the shared emacs libary, and that may require special permission such as being root or having sudo permission. To change this, you can supply the `--prefix` option to configure. See `configure --help` for help on how to influence the `configure` script.
