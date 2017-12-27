Commonly seen in [Slack](https://clojurians.slack.com/messages/hoplon) are questions/confusion as to how Hoplon might perform. There is also a lingering perspective that Hoplon performs poorly, this is generally viewed as superstition by those who use Hoplon frequently.

When first using Hoplon, it is assumed that rebuilding the DOM happens quite frequently and might impact performance negatively.

Here are a few things which might clear that up:

- **Formula Cells** only recalculate their value when the cells they depend upon change, this means recalculation happens infrequently. Only when their dependencies change and this change propagates, ie. a formula cell's current value is not equal to the new value being propagated, when the values are equal propagation stops.

- **The DOM is mostly static** (except for *-tpl macros), the do! multi-method handles most of the dynamism by adding watches to cells.

- ***-tpl macros are caching**, If we remove an element it is cached and then reinserted when needed.

- **Show/Hide elements** with `:toggle`, which is actually very easy, and this solves many use-cases for wanting to add/remove elements to the DOM.

- **JS calculations are faster than directly manipulating the DOM.** If you were previously writing code where you `read-DOM->calculate->write-DOM` repeatedly, this is comparing apples to oranges when considering `read-memory->calculate->write-changes-to-DOM`.