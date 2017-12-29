Commonly seen in [Slack](https://clojurians.slack.com/messages/hoplon) are questions/confusion as to how Hoplon might perform. There is also a lingering perspective that Hoplon performs poorly, this is generally viewed as superstition by those who use Hoplon frequently.

When first using Hoplon, it is assumed that rebuilding the DOM happens quite frequently and might impact performance negatively.

Here are a few things which might clear that up:

- **Formula Cells** only recalculate their value when the cells they depend upon change, this means recalculation happens infrequently. Only when their dependencies change and this change propagates, ie. a formula cell's current value is not equal to the new value being propagated, when the values are equal propagation stops.

- **The DOM is mostly static** (except for *-tpl macros), the do! multi-method handles most of the dynamism by adding watches to cells.

- ***-tpl macros are caching**, If we remove an element it is cached and then reinserted when needed.

- **Show/Hide elements** with `:toggle`, which is actually very easy, and this solves many use-cases for wanting to add/remove elements to the DOM.

- **JS calculations are faster than directly manipulating the DOM.** If you were previously writing code where you `read-DOM->calculate->write-DOM` repeatedly, this is comparing apples to oranges when considering `read-memory->calculate->write-changes-to-DOM`.

## Eagerness

One legitimate performance consideration is the _eagerness_ of Javelin cells. The graph of cell values can certainly thrash CPU and lead to "jank" (http://jankfree.org/) if expensive calculations are triggered in very quick succession, e.g. on a `scroll` or `mousemove` event.

This problem of jank is not specific to, nor exacerbated by Hoplon - although it is not always immediately obvious how to deal with jank caused by eager evaluation of a cell graph.

A common general pattern when working with Javelin is to write functions that accept cells and/or values and return formula cells with "special" behaviour. Here is a simple example demonstrating using this pattern to create a "throttled" lens cell (a lens cell has both "getter" and "setter" functionality):

```clojure
(defn throttle-cell
 "Returns a javelin cell that will only update its value at most once per X ms"
 ([v ms] (throttle-cell v ms (j/cell false)))
 ([v ms locked?]
  {:pre [(number? ms) (j/cell? locked?)]}
  (let [c (j/cell v)
        lock! #(reset! locked? true)
        unlock! #(reset! locked? false)]
   ; Set the lock whenever c changes.
   (add-watch c (gensym) lock!)
   ; Unlock automatically after ms.
   (add-watch locked? (gensym) (fn [_ _ _ n] (when n (h/with-timeout ms (unlock!)))))
   ; Return the throttled cell.
   (j/cell= c #(when-not @locked? (reset! c %))))))
```

We can pass an initial value to this `throttle-cell` and call `reset!` on the returned cell whenever we like, just like a regular cell, but it will only _propagate_ new values to the cell graph at most once every X ms meaning that downstream calculations will not thrash the CPU.

We could also use native Google Closure functionality like the debouncer (https://google.github.io/closure-library/api/goog.async.Debouncer.html) for more sophisticated jank handling, or write more complex custom logic.

## Duplicate calculations

We can also find ourselves duplicating calculations when making repeat use of a CPU heavy formula cell.

Imagine a situation where we have a function that accepts a cell and returns an expensive formula cell:

```clojure
(defn my-fn
  [c]
  {:pre [(j/cell? c)]
   :post [(j/cell? c)]}
  (j/cell= (do-expensive-stuff! c)))
```

Each time we call `my-fn` we will get a _new_ cell that will call `do-expensive-stuff!` every time that `c` changes - _even if we pass the same `c` cell_ to `my-fn` in multiple places. This effectively duplicates the CPU usage for every `my-fn` call, which is not ideal.

We have two simple options to avoid duplication here:

- define a single static formula cell as application state
- memoize `my-fn` using native cljs functionality

The first option is a quick and dirty fix by shifting the `fn` into centralised state:

```clojure
(def my-expensive-cell (j/cell= (do-expensive-stuff! c)))
```

Often you won't want to do this, for all the normal reasons that you might want to avoid application state, and we also lose the ability to paramaterise our logic.

The second option is usually a better solution:

```clojure
(defn -my-fn
  [c]
  {:pre [(j/cell? c)]
   :post [(j/cell? c)]}
  (j/cell= (do-expensive-stuff! c)))
(def my-fn (memoize -my-fn))
```

This works because `memoize` treats the cell passed to `my-fn` itself as the key for its internal lookups, not the changing value of the cell. This covers the case where we re-use the same input cell in multiple places. If we want to memoize on the input cell's _value_ then we can simply memoize `do-expensive-stuff!` instead of `my-fn`.

## More reading

- https://github.com/hoplon/javelin/issues/12#issuecomment-354424522