Complete API documentation is still TODO.

---

In the meantime,
please have a look at the auto-generated [crossclj documentation](https://crossclj.info/ns/hoplon/latest/hoplon.core.cljs.html) to explore the Hoplon API.

---

## Defining custom elements with `defelem`

In Hoplon core, all of the standard HTML tags except `body` and `head` are implemented using the private function `make-elem-ctor`. This function simply invokes a little JS interop to create a single HTML tag.

This facilitates building HTML directly through nested clojure functions.

To create this HTML:

```
<div id="great-id" onclick="alert('foo!');">
  <h1>Hello world!</h1>
  <strong><em>Hoplon is pretty sweet!</em></strong>
</div>
```

We can write the following Hoplon code:

```clojure
(div
  :id "great-id"
  :click #(js/alert "foo!")

  (h1 "Hello world!")
  (strong
    (em "Hoplon is pretty sweet!")))
```
You should notice two things here:

1. We pass **attributes** as keywords to the `div` function to either add HTML attributes or work with events (handled by jQuery under the hood).
2. Any other HTML functions we pass to `div` will be rendered as nested **children**.

### The `defelem` macro

```clojure
(defelem name [attributes children] body)
```

#### Attributes

`attributes` is a map of attribute names as keywords (`:id`, `:class`, `:click`, etc.) to values.

When `defelem` is called it is assumed that all keyword/value pairs will be **attributes**. Hoplon will consolidate all attributes into a single hashmap `attributes`.

All **attribute values** are handled based on their data type. Functions will be handled by the `on!` multimethod and all other values will be handled by the `do!` multimethod.

Any `nil` attributes will NOT trigger `on!` or `do!` and will NOT be rendered to the DOM. For example, `(div :data-foo nil "foo")` renders as `<div>foo</div>` NOT `<div data-foo>foo</div>` or anything else.

We can pass attributes straight through to child elements/tags in combination with additional keyword/value pairs to simply set/enforce some values but inherit others.

```clojure
(defelem html-range [attributes _] (input :type "range" attributes))`
(html-range :min 1 :max 5)
; <input type="range" min="1" max="5" />
```

Of course, if we *do* want to pass in a hash map, this will be handled correctly too:

```clojure
(defelem my-div [attributes children] (div attributes children))
(my-div {:id "hash-me"} "foo")
; <div id="hash-me">foo</div>
```

##### The `on!` multimethod

Any **attributes** that have function values will be handled by the `on!` multimethod. Hoplon core only implements the default case for the multimethod, which will simply bind the passed function to the jQuery event with the same name as the attribute key.

When the event triggers the bound event, the first argument will be the jQuery event. Hoplon implements `IDeref` for the jQuery event to call jQuery's own `.val` on the event's original target element.

As an example, we can use `on!` to respond to the user clicking (triggering the `:click` event) on an `input` by alerting the current text value of the input:

`(input :type "text" :click #(js/alert @%))`

Even though `on!` is provided only with a default case, the multimethod exists so that custom function binding outside of what jQuery provides can be handled in a standard way. Note that when implementing the `on!` multimethod, you are responding to the event being *bound*, NOT the callback being executed.

##### The `do!` multimethod

All values that are not functions are expected to "do something" to the element. The default behaviour implemented by Hoplon simply adds the key/value attribute pair as a key/value HTML pair (as we saw above).

For example, the hash map `{:class "my-class"}` adds the HTML class "my-class":

```clojure
(div {:class "my-class"} "foo")
; <div class="my-class">foo</div>
```

Unlike the `on!` multimethod, Hoplon implements quite a few special cases for the `do!` multimethod beyond the basic attribute handling.

| Attribute | Description |
| --- | --- |
| `:attr` | Used by the default case to set HTML key/value attributes. <br />Expects `:attr {key value}`. <br /><br />If `value` is `false` the `key` attribute will be removed even if previously set. |
| `:value` | Set the HTML value of the element (not just the `value` attribute). Supports checkboxes with `true`/`false` and text values. |
| `:class` | Takes either a map of classes as keywords and `true`/`false` or a HTML-style class string as `"class-one class-two class-three"` and ensures these classes are on the element.<br /><br />HTML-style class strings can only append new classes to an existing element, they do not examine anything that may already exist. This is important when working with `cell=`.<br /><br />For example, let's say we have the following:<br />`(def foo? (cell true))`<br />`(input :class (cell= (if foo? "a b" "a")`<br />`; <input class="a b" />`<br /><br />If `foo?` changes to `false` at a later time, after the input has already rendered with both `a` and `b` classes, the class `b` will NOT be removed.<br />`; After the code above has already run...`<br />`(reset! foo? false)`<br />`; The input does NOT lose the "b" class.`<br />`; <input class="a b" />`<br /><br />Providing a map of classes as keywords with `true` or `false` allows us to *enforce* the existence or absence of a class.<br /><br />For the same example above, using a hash map:<br />`(def foo? (cell true))`<br />`(input :class {:a true :b (cell= (if foo? true))})`<br />`; <input class="a b" />`<br /><br />We can now remove class `b` by updating `foo?`:<br />`; After the code above has already run...`<br />`(reset! foo? false)`<br />`; The input WILL remove the "b" class.`<br />`; <input class="b" />` |
| `:css` | Takes a hash map of CSS rules and applies them to the element. <br /><br />For example:<br /><br />`(div :css {:border "1px solid red" :color "green"} "foo")`<br />`; <div style="border:1px solid red; color: green;">foo</div>` |
| `:toggle` | Toggle visibility of a `div`. Any `true` value will show the element, `false` and `nil` will hide it. <br /><br />Using Javelin cells to dynamically show/hide a div:<br /><br />`(div :toggle (cell= show-my-div?))` |
| `:slide-toggle` | Follows the same logic as `:toggle`, but with a slide up/down animation. |
| `:fade-toggle` | Follows the same logic as `:toggle`, but with a fade in/out animation. |
| `:focus` | Pass anything `true` to trigger a `focus` event. Pass `false` or `nil` to trigger `focusout` on the element. |
| `:select` | Pass anything `true` to trigger a `select` event on the element. |
| `:focus-select` | The value of `:focus-select` is passed to `:focus` and then `:select`. |
| `:text` | The value passed is converted to a string and set as the text of the element using jQuery's `.text` method. |
| `:html` | The value is passed as-is to be used as the inner HTML of the element using jQuery's `.html` method. |
| `:scroll-to` | Pass anything `true` to scroll the top of the page to the position of the element with an animation. |

#### Children

`children` is a list of **children** elements/tags used to facilitate nested HTML structures (if only one element/tag is passed in the list will simply be one element in size).

When `defelem` is called we do not need to ensure that `children` is a list. It is assumed that anything that is not a keyword/value pair is a child. Hoplon will automatically consolidate all these values into a list and pass it as `children`.

e.g.

```clojure
(defelem div-with-a-class [_ children] (div :class "super-class" children))
(div-with-a-class (span "foo") (span "bar"))
; <div class="super-class"><span>foo</span><span>bar</span></div>
```

Similar to how `attributes` accepts a hash map, we can choose to past in a seq of elements if we'd like:

```clojure
(defelem my-div [_ children] (div children))
(my-div [(span "foo") (span "bar")] (span "bing"))
; <div><span>foo</span><span>bar</span><span>bing</span></div>
```

Putting this all together with `attributes` gives us:

```clojure
(defelem my-div
  [attributes children]
  (div  :id "cool"
        (span "first")
        attributes
        children
        (span "last")))

(my-div :class "something"
        {:data-thingie true}
        [(span "foo") (span "bar")]
        (span "bing"))

; <div id="cool" class="something" data-thingie="data-thingie">
;   <span>first</span>
;   <span>foo</span>
;   <span>bar</span>
;   <span>bing</span>
;   <span>last</span>
; </div>
```

#### Return values and nesting

As `defelem` is functional, it must *return* the DOM it is building *free of side effects* (not simply call the tag functions sequentially). Sibling tags work if nested (passed as arguments to another tag/element), but NOT if called directly at the root of `defelem`. To create sibling DOM elements at the root of `defelem`, simply return a seq of the siblings.

This works:

```clojure
(defelem foo-and-bar [_ _] [(span "foo") (span "bar")])
(foo-and-bar)
; <span>foo</span><span>bar</span>
```

This works:

```clojure
(defelem foo-and-bar [_ _] (div (span "foo") (span "bar")))
(foo-and-bar)
; <div><span>foo</span><span>bar</span></div>
```

This does NOT work:

```clojure
(defelem foo-and-bar [_ _] (span "foo") (span "bar"))
(foo-and-bar)
; <span>bar</span>
```

The last example fails because only `(span "bar")` is returned by `foo-and-bar`, meaning `(span "foo")` is never rendered.

#### Destructuring syntax

Hoplon's `defelem` also supports a form of destructuring where `attributes` is assumed for `:keys` even if only `children` is provided in the signature.

```clojure
(defelem my-div
  [{:keys [one two three]} children]
  [(span one)
   (div :id two children)
   (span three)])

(my-div
  :one "a"
  :two "b"
  :three "c"
  (div :id "thing" "foo")
  (div :id "other" "bar"))

; <span>a</span>
; <div id="b">
;   <div id="thing">foo</div>
;   <div id="other">bar</div>
; </div>
; <span>c</span>
```

This destructuring syntax also supports hash map arguments for `attributes`. The HTML produced here is identical to the above call to `my-div`:

```clojure
(my-div
  {:one "a"
   :two "b"
   :three "c"}
  (div {:id "thing"} "foo")
  (div :id "other" "bar"))

; <span>a</span>
; <div id="b">
;   <div id="thing">foo</div>
;   <div id="other">bar</div>
; </div>
; <span>c</span>
```

However, providing both `attributes` and `children` in the signature causes the children tags/elements to be bound to `attributes` and then `children` to be empty - do NOT do this:

```clojure
(defelem my-div
  [{:keys [one two three]} attributes children]
  [(span one)
   (div :id two children)
   (span three)])

(my-div
  :one "a"
  :two "b"
  :three "c"
  (div :id "thing" "foo")
  (div :id "other" "bar"))

; <span>a</span>
; <div id="b"></div> <- no children here!
; <span>c</span>
```

### Rationale for defelem

While Hoplon's native handling of HTML is neat, and more powerful than a traditional template system, it doesn't get us much more than raw HTML if we have to build an entire DOM one tag at a time.

What we really want is the ability to create reusable, parametrized **elements** representing a dynamic (programmable) set of HTML tags that work together in some way.

The system that Hoplon core uses to create individual HTML tags is private, and only really suitable for defining individual HTML specification compliant tags anyway. Hoplon provides a macro called `defelem` for building these custom elements with explicit handling of **attributes** and **children**, which we will see the importance of below.

#### Why not simply use `defn` for HTML tag reuse?

Often, for very simple elements, we could simply use `defn` instead of the `defelem` macro. However, the nature of HTML means handling **attributes** and **children** becomes problematic quickly.

If the DOM structure is simple/static enough to not need any distinction between `attributes` and `children`, `defn` can be used as normal:

```clojure
(defn preset-div []
  (div :class "predefined-class" "foobar"))

(preset-div)
; <div class="predefined-class">foobar</div>
```

However, consider a simple list as a regular function:

```clojure
(defn my-list
  [& items]
  (ul (map li items)))
```

This works fine when you call it like this:

```clojure
(my-list "foo" "bar" "baz")
;=> (ul (li "foo") (li "bar") (li "baz"))
```

But not when you call it like this:

```clojure
(my-list :style "color:red;" "foo" "bar" "baz")
;=> (ul (li :style) (li "color:red;") (li "foo") (li "bar") (li "baz"))
```

or like this:

```clojure
(my-list {:style "color:red;"} "foo" "bar" "baz")
;=> (ul (li {:style "color:red;"}) (li "foo") (li "bar") (li "baz"))
```

The problem is that `my-list` does not know the difference between **attributes** and **children** and so treats *everything* as a child, wrapping it in an `li`.

`defelem` explicitly separates the two arguments for **attributes** and **children** so that the following:

```clojure
(defelem my-list
  [attributes children]
  (ul attributes (map li children)))
```

Allows this to work exactly as we need it to in order to represent HTML:

```clojure
(my-list :style "color:red;" "foo" "bar" "baz")
;=> (ul :style "color:red;" (li "foo") (li "bar") (li "baz"))
```