From https://github.com/realgud/realgud/issues/299#issuecomment-2320916729

1. `(use-package realgud-lldb)` (first!; I use [straight](https://github.com/radian-software/straight.el) but assume same with normal use-package)
2. `(use-package realgud)`
3. Open buffer containing C code (already built with `cc -g3 -O0` etc)
4. `M-x lldb`
5. `realgud:attach-cmd-buffer`
6. Enjoy `b` for `realgud:cmd-break` etc
7. `run` in cmd buffer `*lldb projname shell*`