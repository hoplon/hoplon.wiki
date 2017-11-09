TODO: Expand this page!

# General - Code Autocompletion

Hoplon .cljs.hl and its `page` declaration are not recognised by editors supporting Clojure code. To get autocompletion working you need to use .cljs files instead. [Wiki page describing differences between those two file formats](https://github.com/hoplon/hoplon/wiki/How-is-a-hl-file-different%3F) provides an example .cljs file which could be used instead of .hl files.

# [Atom.io](http://atom.io)
Hoplon support can be added via the Atom Config:

```
"*":
  core:
    customFileTypes:
      "source.clojure": ["hl"]
```

# [vim](http://www.vim.org/)/[neovim](https://neovim.io/)
Minimal vim support for Hoplon files can be added as follows:

```VimL
:au BufRead,BufNewFile *.hl setfiletype clojure
```

Which is basically telling vim to treat every file that ends in .hl exactly as it would treat a clojure file.

# [Spacemacs](http://spacemacs.org/)

Add this to `dotspacemacs/user-config`:

    (add-to-list 'auto-mode-alist '("\\.cljs\\.hl$" . clojure-mode))