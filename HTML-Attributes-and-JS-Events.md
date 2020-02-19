In Hoplon HTML attributes and events are both handled through a consistent interface - element attributes.

Before reading this, you should be familiar with how element attributes are handled by `defelem`.
[[Composing HTML]]

When passing attributes to `defelem` as keyword/value pairs, the data type of the value determines how that attribute is handled by Hoplon. Under the hood, two different multimethods `on!` and `do!` are used to dispatch functionality.

# The `on!` multimethod

Any **attributes** that have **function values** will be handled by the `on!` multimethod. Hoplon core only implements the default case for this multimethod, which will simply bind the passed function to the jQuery event with the same name as the attribute key.

When the event triggers the bound event, the first argument will be the jQuery event. Hoplon implements `IDeref` for the jQuery event to call jQuery's own `.val` on the event's original target element.

As an example, we can use `on!` to respond to the user clicking (triggering the `:click` event) on an `input` by alerting the current text value of the input:

`(input :type "text" :click #(js/alert @%))`

Even though `on!` is provided only with a default case, the multimethod exists so that custom function binding outside of what jQuery provides can be handled in a standard way. Note that when implementing the `on!` multimethod, you are responding to the event being *bound*, NOT the callback being executed.

# The `do!` multimethod

All values that are not functions are expected to "do something" to the element. The default behaviour implemented by Hoplon simply adds the key/value attribute pair as a key/value HTML pair (as we saw above).

For example, the hash map `{:class "my-class"}` adds the HTML class "my-class":

```clojure
(div {:class "my-class"} "foo")
; <div class="my-class">foo</div>
```

`do!` treats Javelin cells as values differently to regular cljs values by adding a watch on their value to retrigger `do!` every time the cell changes. This enables efficient, real time DOM manipulation backed by Javelin.

For example:

```clojure
(def add-class (cell true))
(div :class (cell= (if add-class "my-class")) "foo")
; <div class="my-class">foo</div>
(reset! add-class false)
; <div>foo</div> <-- class removed automatically!
```

Note that `do!` will only detect cells passed as the value and not walk through collections/structured data to attempt to find cells. This means the following will NOT work (won't update dynamically):

```clojure
(def add-class (cell true))
; This will not update dynamically as `do!` is not being passed a cell.
(div :class {"my-class" add-class} "foo")
; This will also not update dynamically, for the same reason.
(div :class {"my-class" (cell= add-class)} "foo")
```

## Default `on!` methods

Unlike the `on!` multimethod, Hoplon implements quite a few special cases for the `do!` multimethod beyond the basic attribute handling.

**You must `require` one of the provided [[Attribute Providers]] before any of the following will work.**

<table>
  <tr>
    <th width=200>Attribute keyword</th><th>Description</th>
  </tr>
  <tr>
    <td align="center">
      <code>:attr</code>
    </td>
    <td>
      Used by the default case to set HTML key/value attributes. <br />
      Expects <code>:attr {key value}</code>. <br /><br />
      If <code>value</code> is <code>false</code> the <code>key</code> attribute will be removed even if previously set.
    </td>
  </tr>

  <tr>
    <td align="center">
      <code>:value</code>
    </td>
    <td>
      Set the HTML value of the element (not just the <code>value</code> attribute). Supports checkboxes with <code>true</code>/<code>false</code> and text values.
    </td>
  </tr>

  <tr>
    <td align="center">
      <code>:class</code>
    </td>
    <td>
      Takes either a map of classes as keywords and <code>true</code>/<code>false</code> or a HTML-style class string as <code>"class-one class-two class-three"</code> and ensures these classes are on the element.
      <br /><br />HTML-style class strings can only append new classes to an existing element, they do not examine or modify anything that may already exist. This is important when working dynamically with <code>cell=</code>.
      <br /><br />For example, consider the following:
      <br /><br /><pre>
(def foo? (cell true))
(input :class (cell= (if foo? "a b" "a")))
</pre>
      This will create an <code>input</code> with both classes <code>a</code> and <code>b</code>.
      <br /><br />If <code>foo?</code> changes to <code>false</code> at a later time, after the input has already rendered, the class <code>b</code> will NOT be removed.
      <br /><br />Providing a map of classes as keywords with <code>true</code> or <code>false</code> is more verbose but allows us to <em>enforce</em> the existence or absence of a class.
      <br /><br />For the same example above, using a hash map:
      <br /><pre>
(def foo? (cell true))
(input :class (cell= {:a true :b foo?}))
</pre>
      We can now remove class <code>b</code> by updating <code>foo?</code> to <code>false</code>. Note also that the <code>cell=</code> MUST wrap the whole hash map, or the `:class` will not be updated dynamically.
    </td>
  </tr>


  <tr>
    <td align="center">
      <code>:css</code>
    </td>
    <td>
      Takes a hash map of CSS rules and applies them to the element.
<pre>
(div :css {:border "1px solid red" :color "green"} "foo")
</pre>
    </td>
  </tr>

  <tr>
    <td align="center">
      <code>:toggle</code>
    </td>
    <td>
      Toggle visibility of a <code>div</code>. Any <code>true</code> value will show the element, <code>false</code> and <code>nil</code> will hide it.
      <br /><br />Example using Javelin cells to dynamically show/hide a div:
<pre>
(div :toggle (cell= show-my-div?))
</pre>
    </td>
  </tr>

  <tr>
    <td align="center">
      <code>:slide-toggle</code>
    </td>
    <td>
      Follows the same logic as <code>:toggle</code>, but with a slide up/down animation.
    </td>
  </tr>

  <tr>
    <td align="center">
      <code>:fade-toggle</code>
    </td>
    <td>
      Follows the same logic as <code>:toggle</code>, but with a fade in/out animation.
    </td>
  </tr>

  <tr>
    <td align="center">
      <code>:focus</code>
    </td>
    <td>
      Pass anything <code>true</code> to trigger a <code>focus</code> event. Pass <code>false</code> or <code>nil</code> to trigger <code>focusout</code> on the element.
    </td>
  </tr>

  <tr>
    <td align="center">
      <code>:select</code>
    </td>
    <td>
      Pass anything <code>true</code> to trigger a <code>select</code> event on the element.
    </td>
  </tr>

  <tr>
    <td align="center">
      <code>:focus-select</code>
    </td>
    <td>
      The value of <code>:focus-select</code> is passed to <code>:focus</code> and then <code>:select</code>.
    </td>
  </tr>

  <tr>
    <td align="center">
      <code>:text</code>
    </td>
    <td>
      The value passed is converted to a string and set as the text of the element using jQuery's <code>.text</code> method.
    </td>
  </tr>

  <tr>
    <td align="center">
      <code>:html</code>
    </td>
    <td>
      The value is passed as-is to be used as the inner HTML of the element using jQuery's <code>.html</code> method.
    </td>
  </tr>

  <tr>
    <td align="center">
      <code>:scroll-to</code>
    </td>
    <td>
      Pass anything <code>true</code> to scroll the top of the page to the position of the element with an animation.
    </td>
  </tr>

</table>