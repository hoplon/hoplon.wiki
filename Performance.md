Commonly seen in [Slack](https://clojurians.slack.com/messages/hoplon) are questions/confusion as to how Hoplon might perform. There is also a lingering perspective that Hoplon performs poorly, this is generally viewed as superstition by those who use Hoplon frequently.

When first using Hoplon, it is assumed that rebuilding the DOM happens quite frequently and might impact performance negatively.

Here are a few things which might clear that up:

- **Formula Cells** only recalculate their value when the cells they depend upon change, this means recalculation happens infrequently. Only when their dependencies change and this change propagates, ie. a formula cell's current value is not equal to the new value being propagated, when the values are equal propagation stops.

- **The DOM is mostly static** (except for *-tpl macros), the do! multi-method handles most of the dynamism by adding watches to cells.

- ***-tpl macros are caching**, If we remove an element it is cached and then reinserted when needed.

- **Show/Hide elements** with `:toggle`, which is actually very easy, and this solves many use-cases for wanting to add/remove elements to the DOM.

- **JS calculations are faster than directly manipulating the DOM.** If you were previously writing code where you `read-DOM->calculate->write-DOM` repeatedly, this is comparing apples to oranges when considering `read-memory->calculate->write-changes-to-DOM`.

## Eagerness

One legitimate performance consideration is the _eagerness_ of Javelin cells. The graph of cell values can certainly thrash CPU and lead to "jank" (http://jankfree.org/) if expensive calculations are triggered in very quick succession, e.g. on a scroll event.

This problem of jank is not specific to, nor exacerbated by Hoplon - although it is not immediately obvious to a casual observer how to deal with jank caused by eager evaluation.

A common general pattern when working with Javelin is to write functions that accept cells and/or values and returns formula cells with "special" behaviour. Here is a simple example demonstrating using this pattern to create a "throttled" lens cell (a lens cell has both "getter" and "setter" functionality):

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

We can pass an initial value to this `throttle-cell` and call `reset!` on it whenever we like, just like a regular cell, but it will only propagate new values to the cell graph at most once every X ms.

