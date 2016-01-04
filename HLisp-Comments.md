When commenting out a form in a .hl file, you should use #_ rather than (comment ...).
So this should work fine:

```
#_ (h3 (text "hello, ~{urpc/user}!"))
```
But this causes problems:

```
(comment (h3 (text "hello, ~{urpc/user}!")))
```