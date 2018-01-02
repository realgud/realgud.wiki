# BashDB Large Files
Large files (>1k lines) may not work with bashdb/realgud/emacs until "frame 0" is run under the bashdb interpreter. A workaround is to send this automatically at debugger startup. Credit to "rocky" for development.
https://github.com/realgud/realgud/issues/205#issuecomment-354851601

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
