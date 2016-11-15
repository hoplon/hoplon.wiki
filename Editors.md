TODO: Expand this page!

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

