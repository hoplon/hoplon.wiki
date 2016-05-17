So far we have seen composable HTML structures in `defelem` and the ability to interact with JS events and HTML attributes through Javelin cells as a unified interface in `on!` and `do!`.

What we haven't seen is the ability to add and remove HTML elements from the DOM dynamically (only create them and update their attributes).

## The problem

The simplest possible example of adding and removing DOM elements would be alternating between two `div` elements based on the truthiness of a cell value.

```clojure
(cell= (if red? (div :id "red") (div :id "black"))
```

This appears to work fine when tested in isolation like this, but in any real application we will quickly see performance problems.

Each time `red?` alternates between `true` and `false` we are building new DOM elements, their associated HTML attributes and also binding event handlers. If this was all that was happening, most applications would not notice much difference between Hoplon and other common DOM manipulation frameworks.

Unfortunately, every `div` created in the above example is never garbage collected, so we have _created a memory leak_. This is a very bad situation for the performance and stability for any application, even a relatively simple SPA.

# The solution: Template Macros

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