First of all you should install [clojure-mode][1].

To recognize hoplon files correctly add this to your `.emacs`

    (add-to-list 'auto-mode-alist '("\\.cljs\\.hl\\'" . clojurescript-mode))

To properly indent hoplon macros. 
The following is extended from [Alan's dotspacemacs][2]:

```
(add-hook 'clojure-mode-hook
            '(lambda ()
               ;; Hoplon functions and macros
               (dolist (pair '((page . 'defun)
                               (loop-tpl . 'defun)
                               (if-tpl . '1)
                               (for-tpl . '1)
                               (case-tpl . '1)
                               (cond-tpl . 'defun)))
                 (put-clojure-indent (car pair)
                                     (car (last pair))))))
```

If using **spacemacs**, place this in your `dotspacemacs/user-config`.

[1]: https://github.com/clojure-emacs/clojure-mode
[2]: https://github.com/alandipert/dotfiles/blob/master/dotfiles/spacemacs