## Hello friend, and welcome to the world of Hoplon!

[Hoplon] is a [ClojureScript] library that unify some of the web platform's 
idiosyncrasies and present a fun way to design and build single-page web
applications.

This page will walk you through installing the necessary tools and creating a
toy application. Please feel free to edit this page if you notice errors or
have ideas about improving it.

If you need help or have questions along the way, don't hesitate to join our
community. We can be found in:

* [#hoplon][hoplon-slack] on [Clojurians] Slack

## Tooling up

### OS

You can use any OS that runs the jvm and nodejs. That includes Linux, MacOs and Windows.

### Editor

You can use whatever editor you are most comfortable working with Clojure and
ClojureScript in.

## Start from a template

Install [deps-new](https://github.com/seancorfield/deps-new) if you haven't already:

    clojure -Ttools install io.github.seancorfield/deps-new '{:git/tag "v0.5.1"}' :as new

And then generate a starter project with:

    clojure -Sdeps '{:deps {io.github.hoplon/project-template {:git/tag "v0.2.0" :git/sha "5a10650"}}}' -Tnew create :template hoplon/hoplon :name example/address-book

The above command creates an `address-book` directory wherever you ran it. The directory has the following structure:

    address-book/
    ├── LICENSE             - The suggested license, you can change it to any license that you want.
    ├── package.json        - Dependencies from npm
    ├── package-lock.json   - Lockfile of npm dependencies
    ├── public              - This directory will contain the resulting javascript from building the application
    │   └── index.html      - The html that will load the application javascript.
    ├── README.md           - A basic readme with instructions on how to setup and run the application
    ├── shadow-cljs.edn     - ClojureScript dependencies and build configuration
    └── src                 - Your application code goes in this directory
        └── address_book
            ├── main.cljs   - The application entry point.
            └── view.cljs   - Your application user interface

## Building

Hoplon promotes a style of application development characterized by continuous
compilation and continuous browser reload. We make and save changes to source files
and observe the effect in a browser. But you are free to use a ClojureScript repl if
that suits your style better.

### Build for development

First, `cd` into the newly-created project's directory:

    cd address-book

Install node dependencies (you will only need to do this again if you change
your npm dependencies on `package.json`:

    npm install

Then run the build tool in development mode:

    npx shadow-cljs watch app

Finally, open [http://localhost:8000/](http://localhost:8000/) and see a greeting.

### Build for production

Just do:

    npx shadow-cljs release app

Then, copy the static files that appeared in your project's `public/` dir.
Host these files with your favorite hosting provider.

## Editing

After doing `npx shadow-cljs watch app` it is time for live editing! Open up `src/address_book.view.cljs` in your editor. You'll see something like this:

```clojure
(ns address-book.view
  (:require
    [hoplon.core :as h]
    [javelin.core :as j]))

(j/defc hello-message "Hello Hoplon!")

(defn hello []
  (h/div
    (h/h1 hello-message)
    (h/button :click #(swap! hello-message str "!")
      "More !")))
```

### Philosophical aside

Weird, huh? You're looking at an unholy combination of ClojureScript and HTML.
We can get away with this because Lisp is a fundamental idea that subsumes
other, less-fundamental ideas... like HTML.

This view - that Lisp is the highest programming ground - is a theme in Hoplon.
Whenever we don't know how to do something, we think: how would we solve this
with Lisp?

This is what we did with the DOM. You see, for a long time we had difficulty
building web applications we were happy with. The difficulty always seemed to
be around unifying the programming environment of JavaScript with the document
environment of HTML. The two seemed always at odds.

After ClojureScript came out and we had our favorite programming language in
the browser, we were empowered to think: what if HTML **is** Lisp, and we just
need to start treating it that way?

So, we did. We made a set of functions for constructing DOM nodes, with names
like `body` and `h1`. Then, we started putting them together the way we would
with any other Lisp program. We were then able to write ClojureScript programs
that evaluated to the applications we were trying to build.

## Back to reality

Wow sorry about that, let's get back to editing this file. Change the string
`"Hello Hoplon!"` to say `"Lisp Rules!"` and save the file. Look at your browser
and you should see the updated message.

## Javelin and Cells

So far, we've applied fancy programming tools and technology to the task of
creating a static document. This could have been much more easily accomplished
by creating a normal HTML file.

It's time now to leverage the fact we have a JavaScript runtime available, and
start building an application a user can dynamically interact with.

Dynamic interaction implies that our application will change states, and a
changing of state implies some kind of mutation. Fortunately Clojure supplies a
concept and set of abstractions we can use to model this mutation in the form
of *reference types*.

In Clojure and ClojureScript, a reference type is a kind of box containing a
value that might change over time. The `atom` is perhaps the most common
reference type. All reference types implement the `deref` interface for seeing
the value in the box, but each have different ways of modifying the value in
the box.

Javelin, a ClojureScript library we use in Hoplon applications, provides a
reference type -- the *cell* -- designed specifically to mitigate the
difficulty of coordinating state transitions in a browser setting. Like all
reference types, cells always have values and can be `deref`'d. Unlike other
reference types, cells can be wired together to form state machines analagous
to those one can build in spreadsheet applications like Excel.

### Using cells

We have a cell in the example, it is defined using `j/defc`:

```clojure
(j/defc hello-message "Hello Hoplon!")
```

This is an *input cell*. There are two kinds of cells in Javelin, input
and formula. Input cells are for collecting values from the user or elsewhere,
and formula cells are for responding to values, just like in a spreadsheet.

### Seeing cells

In the same way that you can attach charts to cells in a spreadsheet, you can
attach DOM nodes to cells in a Hoplon application. Our cell is being used to create an h1 node:

```clojure
(h/h1 hello-message)
```

### Changing input cells

Input cells are modified the same way ClojureScript atoms are - using `swap!` and `reset!`.
You can see an example using the click event in the code:

```clojure
(h/button :click #(swap! hello-message str "!")
  "More !")
```
It will add more `!` chars to our message. You can try to click the button and see the changes.

You can try other events too. Replace

```clojure
(h/h1 hello-message)
```

with:
```clojure
(h/h1 :mouseover #(swap! hello-message str "?") hello-message)
```

Now, mousing over the `h1` will add `?` chars to the message, and clicking the button will
add `!` chars. Magical.

### Formula cells

We've created input cells, attached them to the DOM, and collected user input,
but we have yet to create our own formula cell directly. Let's make one. Right
after `(j/defc hello-message ...)` in `view.cljs`, type this in:

```clojure
(j/defc= message-char-count (count hello-message))
```

Then, after `h/button` in `h/div`, make a new paragraph like this one:

```clojure
(h/p (h/text "The message has ~{message-char-count} chars."))
```

Your whole file should look like this after all the changes we did until now:
```clojure
(ns address-book.view
  (:require
    [hoplon.core :as h]
    [javelin.core :as j]))

(j/defc hello-message "Hello Hoplon!")
(j/defc= message-char-count (count hello-message))

(defn hello []
  (h/div
    (h/h1 :mouseover #(swap! hello-message str "?") hello-message)
    (h/button :click #(swap! hello-message str "!")
      "More !")
    (h/p (h/text "The message has ~{message-char-count} chars."))))
```

Now, the paragraph's content will start with `The message has 11 chars.` and the
number will increase as you add more chars. As you can see, the `text` macro supplies
stringinterpolation. `text` returns a Text node containing the interpolated string.

### Cell attributes

So far, we've seen attributes used to install event callbacks, and cells used
to supply text node values of DOM elements, but we haven't seen a cell used as
an attribute value. This is possible too.

Add this to `view.cljs` after `(j/defc= message-char-count ...)`:

```clojure
(j/defc= color (if (even? message-char-count) "blue" "red"))
```

`color` is a formula cell that alternates between "blue" and "red" string
values depending on whether `clicks` is even. Let's hook it up to a DOM node's
CSS. Change our `p` element from this:

```clojure
(h/p (h/text "The message has ~{message-char-count} chars."))
```

to this:

```clojure
(h/p :style (j/cell= (str "color:" color))
  (h/text "The message has ~{message-char-count} chars."))
```

We created an anonymous formula cell over `color` that returns a reactive CSS
fragment. As the value of `clicks` changes, you should see the color of the
paragraph change. Epic.

## Displaying collections

We've connected DOM nodes to input cells via events and cells to DOM nodes
using cell attributes and text, but all of the values in play so far have been
"scalars". That is, we haven't mapped a sequence or list into the DOM
reactively. Let's do that now.

### Making a sequence

Add the following below `(def clicks ...)`:

```clojure
(j/defc history [])
(add-watch hello-message :history #(swap! history conj %3))
(j/cell= (js/console.log history))
```

This accomplishes the following

1. An input cell, `history`, is created with an initial value of `[]`.
1. A watch is added to `clicks` that appends to `history` with the former value
   of `clicks` every time it changes.
1. An anonymous cell continuously pretty-prints the value of `history` to the
   JavaScript console as its value changes.

Go ahead and reload the page and open up the JavaScript console. As you click
the button, you'll see the new values of `history` being printed. `cell=` and
`js/console.log` used together are an easy way to see what cells are doing
without attaching them to DOM nodes. This is a great way to debug.

### Display sequence in DOM

Now we have a vector of numbers. Let's see an ordered list of the click cell's
history. Put the following in `div`:

```clojure
(h/ul
  (h/loop-tpl :bindings [h history]
    (h/li (j/cell= (str "Message was: " h)))))
```

First, `loop-tpl` is a macro, and its name is an abbreviation of
"loop-template". It's a macro because it accepts code -- the *template* -- as
an argument. It's used to efficiently display sequential ClojureScript values
contained in cells in the DOM. A special technique is required because DOM
nodes don't behave like other objects on the JavaScript heap. They are not
garbage collected.

The "template" code is what `loop-tpl` will base the elements it creates and
manages on.

Here is a fancier usage of `loop-tpl` that alternates the background colors
of items in the `ul`:

```clojure
(h/ul
  (h/loop-tpl :bindings [[bg h] (j/cell= (map vector (cycle ["#eee" "#fff"]) history))]
    (h/li :style (j/cell= (str "background-color:" bg ";"))
      (h/text "Message was: ~{h}"))))
```

Notice how destructuring is available in the `:bindings` vector. `bg` and `h`
are cells.

## The end

Congratulations, you learned almost all there is to know about Hoplon!

For more examples, check out the [Hoplon demos](https://github.com/hoplon/demos).
For a thorough introduction to Hoplon and comparison to other technologies, check
out Micha Niskin's talk, ["Hoplon and Javelin, WebDev Alternate
Reality"](https://www.youtube.com/watch?v=UoZyyo2Bwr8)

[ClojureScript]: http://github.com/clojure/clojurescript
[Hoplon]: https://hoplon.io
[Clojurians]: http://clojurians.net/
[hoplon-slack]: https://clojurians.slack.com/messages/hoplon/