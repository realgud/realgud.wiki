People have reported problems getting this to run from git in spacemacs. I believe the cause of this is how `require-relative` and `require-relative-list` work. However if you want to install packaged versions
add this to your `.spacemacs` equivalent: 

```
(dotspacemacs-additional-packages '(realgud realgud-pry realgud-maxima)  ;; ... adjust to other realgud packages
``` 
