# BashDB Large Files

A long-time know problem of bashdb is its slowness in loading a large file. As a result of this, files with more than 1,000 lines may not show the source code in realgud until "frame 0" is run under the bashdb interpreter. (I think there is a timing issue in the realgud callback mechanism)

A workaround is to add an additional `frame 0` command which gives realgud another opportunity to observe the current position. 

To send this automatically at debugger startup, you can run `bashdb-large`. 

```
(defun bashdb-large (&optional opt-cmd-line no-reset)
  (interactive)
  (let ((cmd-buf
	 (realgud:run-debugger "bashdb"
			       'bashdb-query-cmdline
			       'bashdb-parse-cmd-args
			       'realgud:bashdb-minibuffer-history
			       opt-cmd-line no-reset)
	 ))
    (if cmd-buf
	(let ((process (get-buffer-process cmd-buf)))
	  (if (and process (eq 'run (process-status process)))
	      (with-current-buffer cmd-buf
		(sleep-for 1)
		(realgud-command "frame 0" nil nil nil)
		)))
      )
    ))
```
