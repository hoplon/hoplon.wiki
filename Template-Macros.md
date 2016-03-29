# Template Macros

Statically allocated dom conditionals around javelin cells.

DOM objects are conditionally inserted/removed based on the cell values. When objects are removed they are cached for future cell changes.

#### Template Macros control flow

```clj
    (def pred? (cell= true))

    (if-tpl pred?
      (div "hello")
      (div "world"))
```
> ...which renders in the DOM as:

```html
  <div "hello">
```


#### They also cache their results
When we say "cache", we don't mean that the template will at all be rendered outdated and static. The formula cells within that component will work as expected. Caching simply means that the template won't be rebuilt each time the condition changes.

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

#### The List

The list of all template macros are as follows. All of these macros with the exception of loop and case are modeled after the standard clojure flow controls, and you may expect the usage and signature to match.
- `loop-tpl`
- `for-tpl`
- `if-tpl`
- `case-tpl`
- `cond-tpl`

## Caveats and Gotchas

As of this writing, template macros must exist as children of elements. See https://github.com/hoplon/hoplon/wiki/Raw-material#loop-tpl-cannot-be-a-child-of-a-custom-component