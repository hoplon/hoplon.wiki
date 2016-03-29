# Template Macros

Statically allocated dom conditionals around javelin cells.

DOM objects are conditionally inserted/removed based on the cell values. When objects are removed they are cached for future cell changes.

> A small demo...

```clj
    (def pred? (cell= true))

    (if-tpl pred?
      (div "hello")
      (div "world"))

    //in dom
    <div "hello">
```

> A caching demo...

```clj
    (if-tpl pred?
      (do (.log js/console "making div 1") (div "one"))
      (do (.log js/console "making div 2") (div "two")))
```

Thanks to caching the div is only constructed once! Alternating `pred?` every second will swap div's...

```clj
    (with-interval 1000 (swap! pred? not))
```

However the console will only show two lines of output. Additionally construction is lazy, so div's will only be created once they are needed.

Cached objects are stored outside the DOM, even tho these items are not "visible" they may not be garbage-collected.

The list of all template macros are as follows. All of these macros with the exception of loop and case are modeled after the standard clojure flow controls, and you may expect the usage and signature to match.
- `loop-tpl`
- `for-tpl`
- `if-tpl`
- `case-tpl`
- `cond-tpl`