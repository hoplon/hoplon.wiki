So far we have seen composable HTML structures in `defelem` and the ability to interact with JS events and HTML attributes through Javelin cells as a unified interface in `on!` and `do!`.

What we haven't seen is the ability to add and remove HTML _elements_ from the DOM dynamically (only create them on page load and update their attributes).

## The problem: memory leaks

The simplest possible example of adding and removing DOM elements would be alternating between two elements based on the truthiness of a cell value.

```clojure
(cell= (if red? (div :id "red") (span :id "black"))
```

Note that if we were alternating between two `div` elements it would be simpler and more efficient to control the `:id` from a cell: `(div :id (cell= red? "red" "black"))`. In this case however, we also need to alternatively build `div` and `span` elements so simply controlling the `:id` will not be enough.

This appears to work fine when tested in isolation like this, but in any real application we will quickly see performance problems.

Each time `red?` alternates between `true` and `false` we are building new DOM elements, their associated HTML attributes and also binding event handlers. If this was all that was happening, most applications would not notice much difference between Hoplon and other common DOM manipulation frameworks.

Unfortunately, because of a limitation in Hoplon/Javelin/JS, every HTML element created in the above example is never garbage collected, so we have _created a memory leak_. This is a very bad situation for the performance and stability for any application, even a relatively simple SPA.

## The solution: Template Macros

Hoplon provides 5 macros to dynamically control the DOM through Javelin cells modelled on standard clojure flow controls.

- `loop-tpl`
- `for-tpl`
- `if-tpl`
- `case-tpl`
- `cond-tpl`

Each of these macros enforce two rules that together avoid memory leaks and improve performance:

1. Only the minimum DOM required to match current cell values will be created
2. DOM elements are only ever created once. They will be reused if needed, never rebuilt.

For example, we replace our above red/black example with `if-tpl`, a template macro designed to mirror the native `if`:

```clojure
; A
(defc red? true)
(if-tpl red? (div :id "red") (span :id "black"))
; We have `<div id="red"></div>` in the DOM.
; At this point template rule #1 guarantees that the black span
; does not exist anywhere in the DOM or in memory as it is not yet needed.

; B
(reset! red? false)
; We have `<span id="black"></span>` in the DOM.
; The if-tpl keeps `<div id="red"></div>` in memory for reuse later but it is not in the visible DOM.

; C
(reset! red? true)
; We have `<div id="red"></div>` in the DOM once more.
; The div visible in the DOM is the same element that was stored by if-tpl in B.
; The black span has now been moved to memory by the if-tpl for reuse later but it is not in the visible DOM.

; D
(reset! red? false)
; At this point both the visible DOM and in-memory invisible HTML elements are identical to B.
; No additional HTML elements have been created, and never will be, no matter how many times red? is toggled.
```

### for-tpl

Create a list of HTML elements from a CLJS collection.

```clojure
(defc xs ["a" "b" "c"])
(for-tpl [x xs] (div x))
; <div>a</div><div>b</div><div>c</div>
```

### if-tpl

Create one of two HTML elements based on a predicate.

```clojure
(defc t "true")
(defc f "false")
(defc ? false)
(if-tpl ? (div t) (span f))
; <span>false</span>
```

### case-tpl

Create one HTML element from a list of options.

```clojure
(defc route :about)
(case-tpl route
          :home (div "Hello world!")
          :about (div "We are a small team of passionate")
          :contact (div "hello@example.com")
          (div "four oh four"))
; <div>We are a small team of passionate</div>
```

### cond-tpl

Create one HTML element from a list of options using predicates.

```clojure
(defc random-number 4)
(cond-tpl (= random-number 4) (div "totally random!")
          (= random-number 0) (div "something went wrong...")
          (> random-number 4) (div "balloons")
          :else "bananas"
; <div>totally random!</div>
```

### loop-tpl

Identical to `for-tpl` but relying on a special `:bindings` attribute. This is supported in the HTML form of Hoplon (using HTML instead of HLisp) where everything must behave as HTML attributes (keyword/value pairs).

`loop-tpl` largely exists for backwards compatibility/historical reasons and should not be used for new work. We recommend the use of `for-tpl` instead as the syntax is simpler and standardised.

```
(defc xs ["a" "b" "c"])
(loop-tpl :bindings [x xs] (div x))
; <div>a</div><div>b</div><div>c</div>
```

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

DOM objects are conditionally inserted/removed based on the cell values. When objects are removed they are cached for future cell changes.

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

## Caveats and Gotchas

As of this writing, template macros must exist as children of elements. See https://github.com/hoplon/hoplon/wiki/Raw-material#loop-tpl-cannot-be-a-child-of-a-custom-component