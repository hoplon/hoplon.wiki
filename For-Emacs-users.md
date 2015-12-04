First of all you should install [clojure-mode][1].

To recognize hoplon files correctly add this to your `.emacs`

    (add-to-list 'auto-mode-alist '("\\.cljs\\.hl\\'" . clojurescript-mode))

[1]: https://github.com/clojure-emacs/clojure-mode