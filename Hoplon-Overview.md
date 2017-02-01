# Hoplon Overview

## Table of Contents

* [Introduction](#introduction)
  * [What's Hoplon?](#whats-hoplon)
  * [Using this document](#using-this-document)
  * [Basic development setup](#basic-development-setup)
    * [Install the Java Development Kit](#install-the-java-development-kit)
      * [Windows and Mac](#windows-and-mac)
      * [GNU/Linux](#gnulinux)
    * [Install Boot](#install-boot)
    * [Create a scratch project for experimenting](#create-a-scratch-project-for-experimenting)
* [Components](#components)
  * [HLisp](#hlisp)
    * [.cljs.hl file format](#cljshl-file-format)
    * [.cljs file format](#cljs-file-format)
      * [Generating HTML without .cljs.hl](#generating-html-without-cljshl)
      * [.cljs file with manual HTML](#cljs-file-with-manual-html)
    * [Relationship to HTML and prerender](#relationship-to-html-and-prerender)
  * [Custom Components](#custom-components)
    * [Component definition and invocation](#component-definition-and-invocation)
    * [Higher-order functions and components](#higher-order-functions-and-components)
    * [Component libraries](#component-libraries)
    * [`defelem` convenience macro](#defelem-convenience-macro)
* [Components with cells](#components-with-cells)
* TODO [Remotes](#remotes)
* TODO [Advanced Topics]()
  * TODO [Routing]()
  * TODO [do! and on! multimethods]()
  * TODO [Lenses]()
* TODO [Appendix A: Comparison of Components and Cells to React](#appendix-a-comparison-of-components-and-cells-to-react)
* TODO [Appendix B: CQRS](#appendix-b-cqrs)
* TODO [Appendix C: Alternative Backends](#appendix-c-alternative-backends)
* TODO [FAQ](#faq)
* [Glossary of terms, functions, macros, acronyms](#glossary-of-terms-functions-macros-acronyms)

# Introduction

## What's Hoplon?

[Hoplon][hoplon.io] is a [ClojureScript][cljs] and [Clojure][clj] framework for
developing [Single-page Applications][spa].

Hoplon is delivered as a set of libraries that can be composed to create
ClojureScript SPAs, optionally with a Clojure backend.

In particular, Hoplon applications are usually made up of three things:
*components*, *cells*, and *remotes*.

1. *components* are ClojureScript functions that return other components
   or [DOM nodes][domnode] and are composed to form user interfaces.
   * control how the application **looks at any one time**
   * delivered by the [hoplon/hoplon][hh] library
1. *cells* are ClojureScript reference types that are composed to perform
   transactional state transitions in response to user or server-sent events.
   * control how the application **looks and behaves over time**
   * delivered by the [hoplon/javelin][hj] library
1. *remotes* are Clojure functions that can be called asynchronously from
   ClojureScript. Instead of returning a value, these functions cause
   client-side cells to be updated.
   * control how the application **interacts with the outside world**
   * delivered by the [hoplon/castra][castra] library

## Using this document

This document is intended to convey enough information about Hoplon for you to
make a decision about whether or not to use it, and to get you started if you do.

If you are assessing Hoplon, in addition to reading this document you may
consider setting your computer up for Hoplon development. It takes about 10
minutes.

Otherwise, you can skip ahead to [Components](#components) to learn more about
Hoplon without setting up a development environment.

## Basic development setup

Follow the instructions below to set up your computer to develop Hoplon
applications. Windows 10, recent versions of OS X, and most distributions of
GNU/Linux are suitable operating systems. Windows 7 may or may not work. If you
are on Windows 7, you should consider developing on
an [Ubuntu VM](http://askubuntu.com/a/153098).

### Install the Java Development Kit

First, you'll need to install the "Java Development Kit" or JDK on your
computer. You need version 8 or higher, so even if you have version 8 or
below already installed, you should install the latest version.

You can check which version of the JDK you have installed by trying `javac -version` in a terminal or console.  If it reports 1.8, you can skip this section.

> Note: JDK version 8 is also referred to in some places as JDK version 1.8.  They are the same version.

Among other things, the JDK includes the `java` and `javac` commands. `java`
starts the "Java Virtual Machine" or JVM, which is the platform that Clojure
code runs in. `javac` compiles `.java` files.

The workshop is oriented around the web browser platform and ClojureScript, but
the tools we'll be using (boot, the ClojureScript compiler) are
JVM/Clojure-based.

#### Windows and Mac

JDKs for various platforms can be downloaded here:
http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html If
you are on Windows or Mac, this is where you should obtain the JDK.

#### GNU/Linux

OpenJDK, an open-source version of Oracle's "official" JDK, might also be
available for your platform. It is also suitable. If you are using GNU/Linux, it
might be easier for you to install OpenJDK through your package manager than to
download and install the Oracle JDK.

### Install Boot

Follow the instructions for installing `boot` for your platform here:
https://github.com/boot-clj/boot#install

### Create a scratch project for experimenting

Now that you have Boot installed, you can scaffold a bare-bones Hoplon project
with the following command in a shell:

```
boot -d seancorfield/boot-new new -t hoplon -n hoplon-test-project
```

This should create a directory called `hoplon-test-project` with a structure similar to this:

```
hoplon-test-project/
├── assets
│   └── app.css
├── boot.properties
├── build.boot
├── README.md
└── src
    └── index.cljs.hl
```

Enter the directory. To start continuous compilation and a local development server, run:

```
boot dev
```

Open http://localhost:8000 in your browser. Then, open `src/index.cljs.hl` in
your favorite text editor. You should see the page reload automatically when you
save changes.

# Components

## HLisp

User-defined components and the browser's native DOM nodes are aligned through a
set of conventions we call [HLisp][hlisp]. [hoplon/hoplon][hh] provides optional
`hoplon` and `prerender` [Boot][bootclj] tasks to make working with HLisp
easier.

For example, this HTML fragment:

```html
<span class="urgent">
  <a href="http://www.zombo.com/">Zombo</a>
</span>
```

can be expressed in ClojureScript using HLisp conventions as:

```clojurescript
(span :class "urgent"
  (a :href "http://www.zombon.com/" "Zombo"))
```

In the example above:

1. `span` and `a` are function calls to constructor functions defined in [hoplon.core][hoplon.core].
1. Constructor functions parse their arguments for attribute pairs and children, and apply the attribute values and append child nodes to the elements they return.
1. Strings like `"Zombo"` are parsed as DOM text nodes and appended to their parent element.

To simplify the programmatic creation of nodes, HLisp also supports map syntax for attributes:

```clojurescript
(span {:class "urgent"}
  (a {:href "http://www.zombon.com/"} "Zombo"))
```

### .cljs.hl file format

Hoplon applications are typically developed and deployed with
the [Boot][bootclj] build tool. To ease the use of HLisp, [hoplon/hoplon][hh]
contains a `hoplon` Boot task for converting `.cljs.hl` files into `.cljs` and
`.html` files.

The resulting `.cljs` files can then be compiled to `.js` using the
ClojureScript compiler. The generated "entrypoint" `.html` files are configured
to load that `.js` on page load.

`.cljs.hl` files implicitly refer functions and macros from the `hoplon.core`
and `hoplon.javelin` namespaces.  Here is a minimal `index.cljs.hl`:

```clojurescript
(page "index.html")

(html
  (head
    (title "Hello world"))
  (body
    (p "Hello world")))
```

1. `page` is a macro like `ns`, except instead of defining a namespace, it defines an HTML file to output
1. `page` supports `:require` clauses DSL, same as `ns`
1. `html` is a special constructor function that loads its children as the page content on page load

> Note that the `meta` HTML tag constructor function is called `html-meta` so as
> not to conflict with the `meta` function provided by ClojureScript.

Hoplon applications typically start as a single `index.cljs.hl` file. As the
application grows, functions tend to be extracted into normal `.cljs` files and
then included from `.cljs.hl` files.

### .cljs file format

It's also possible to write Hoplon applications:

1. Without `.cljs.hl` files, but still using the `hoplon` task to generate entrypoint HTML
1. Without the Hoplon Boot task, by manually creating entrypoint HTML

#### Generating HTML without .cljs.hl

Metadata can be added to a namespace symbol in a regular `.cljs` file to
indicate to the Hoplon task what HTML to generate:

`src/app/index.cljs`:
```clojurescript
(ns ^{:hoplon/page "index.html"} app.index
  (:require [hoplon.core :as h]))
 
(h/html
  (h/head
    (h/title "Hello world"))
  (h/body
    (h/p "Hello world")))
```

#### .cljs file with manual HTML

Boot and the `hoplon` task are not required to use the Hoplon libraries in
a [Leiningen][lein]-based
project. [See this blog post by Dmitri Sotnikov][hoplon-lein] for further
explanation.

### Relationship to HTML and prerender

While HLisp-style ClojureScript and HTML files describe the same thing - the
structure of a document or document fragment - HLisp is **not** an alternative
HTML syntax. That is, HLisp is not converted to HTML. It is converted ultimately
to JavaScript, via ClojureScript.

As such, HTML files in Hoplon projects usually only serve the purpose of
including and loading JavaScript. They are the entrypoint.

[hoplon/hoplon][hh] does include a `prerender` task that
uses [phantomjs][phantomjs], a headless browser. to load Hoplon applications and
dump the resulting DOM as HTML. This can be useful for [SEO][seo] or to present
content, such as a "Loading" page, that should be visible before JavaScript is
loaded.

While the `prerender` task could be used to build "static sites" with Hoplon,
this isn't usually done, and is not recommended. If you need to build a large
static content site, you should consider [perun][perun] or some other static
site generation tool.

## Custom Components

Custom components in Hoplon are functions that return other custom components or
native browser elements.

### Component definition and invocation

```clojurescript
(page "index.html")

(defn say-hello [msg]
  (p msg))

(html
  (head
    (title "Hello world"))
  (body
    (say-hello "Hello world")))
```

Here, `say-hello` is user-defined function that takes a string argument and
returns a `p` node with a single child, the text node of `msg`.

### Higher-order functions and components

Because components are functions, they can be passed to [higher-order functions][hof] like `map`:

``` clojurescript
(page "index.html")

(defn make-list [& items]
  (ol (map li items)))
  
(html
  (head
    (title "Hello world"))
  (body
    (make-list "one" "two" "three")))
```

In this example:

1. `make-list` takes any number of `items`, which should be strings
1. The expression `(map li items)` maps the `li` constructor function over each string, resulting in a sequence of `li` nodes
1. Each `li` produced by the `map` expression is appended to a new `ol` and the
   `ol` is returned. This demonstrates the HLisp convention that sequence
   arguments to constructor functions are appended to the resulting element.
   * `apply` could also be used to construct an `ol` with children: `(apply ol (map li items))`

### Component libraries

Components can be extracted from `.cljs.hl` files into `.cljs` files where they
can be organized to taste.

`make-list` could be extracted to a `.cljs` file and referenced from
`index.cljs.hl` by putting it in a file called `src/app/components.cljs`:

``` clojurescript
(ns app.components
  (:require [hoplon.core :as h]))

(defn make-list [& items]
  (h/ol (map h/li items)))
```

`src/index.cljs.hl` becomes:

``` clojurescript
(page "index.html"
  (:require [app.components :as c]))

(html
  (head
    (title "Hello world"))
  (body
    (c/make-list "one" "two" "three")))
```

Medium to large-sized Hoplon applications typically consist of a small number of
`.cljs.hl` files and a set of component libraries in `.cljs` files.

Component libraries can also be extracted to separate Maven artifacts and
distributed via [Clojars][clojars] or some other [Maven repository][mvn].

### `defelem` convenience macro

The Hoplon-provided component constructors like `p` and `a` can receive
attributes either as a map, or as a sequence of attribute name-value pairs
succeeded by any number of child components.

This functionality is extended to user-defined custom components using the `defelem` macro for defining components.

For example, consider this updated version of `make-list` (`hoplon.core` is abbreviated as `h`):

``` clojurescript
(defn make-list [attrs & items]
  (h/ol attrs (map h/li items)))
```

When it's called like this:

``` clojurescript
(make-list {:class "big"} "one" "two" "three")
```

It evaluates to a DOM structure like this:

``` html
<ol class="big">
  <li>one</li>
  <li>two</li>
  <li>three</li>
</ol>
```

But it doesn't work when it's called like this:

``` clojurescript
(make-list :class "big" "one" "two" "three")
```

The problem is that the attribute `:class` is taken as the `attrs` argument,
which needs to be a map in order to be passed to `h/ol` as an attribute map. The
class name, `"big"`, is taken as a child text node, not as the value of the
`:class` attribute.

We can define `make-list` using `defelem` so that attributes and childen are
properly parsed, and provided as the arguments `attrs` and `kids` inside the
function body:

``` clojurescript
(h/defelem make-list [attrs kids]
  (h/ol attrs (map h/li items)))
```

`defelem` is a macro defined in the [hoplon.core][hoplon.corec] Clojure
namespace.

Like other macros defined in the `hoplon.core` Clojure namespace, it is usable
without qualification in `.cljs.hl` files.

# Components with cells

By themselves, [components](#Components) are *static*. That is, they don't
change in response to events from the user or server. Without reactivity,
components described with HLisp offer no benefit over regular markup such as
that found in HTML files.

**Cells** provide a way to model changes in data in a SPA in response to events.
Cells can be *wired* to components, and so can be used to dynamically modify the
attributes or children associated with a component.

Cells are:

* reference types like atoms
* provided by the [hoplon/javelin][hj] library
* similar to the cells in spreadsheets; automatically and consistently propagate data dependency changes
* the way interactivity and reactivity in Hoplon applications are modeled
* not tied to the other parts of Hoplon; can be used in any ClojureScript project

This section will not be a comprehensive explanation of the Javelin library.
Instead, we will introduce Javelin cells and then focus mostly on the
relationship between cells and components in a Hoplon SPA. For a thorough
introduction to Javelin you can check out the [Javelin README][hj].

## Cells crash course

### Including Javelin functions and macros

Javelin functions and macros are referred automatically into sources with the
`.cljs.hl` extension in Boot-based Hoplon projects. In a regular `.cljs` file,
you can include Javelin using something like this:

``` clojurescript
(ns your-ns
  (:require [javelin.core :refer [cell] :refer-macros [cell=]]))
```

### Input cells

The `javelin.core/cell` function is used to create new "input" cells.

Input cells can do everything ClojureScript's native atoms can do:
``` clojurescript
; Create a cell named x with an initial value of 0
(def x (cell 0)) 

; Increment the value of x
(swap! x inc)

; Set the value of x to 0
(reset! x 0)

; Print the new value of x every time it changes
(add-watch x :log (fn [_ _ _ v] (.log js/console v)))
```

In addition, input cells can contribute to the value of *formula cells*, which
we'll get into shortly.

In practice, input cells are used to "collect" the values of events coming from
the user or server, such as clicks, key presses, or updates.

In the callback functions for events, new values are saved to one or more input
cells with `swap!` or `reset!`.

The practice of putting the value associated with an event into a cell in
response to an event is an alternative to calling more functions or firing more
events. **Cells provide an important level of indirection** that promotes a
value-oriented — not event-oriented — way of modeling an application's behavior.

Instead of an application's behavior being defined directly by the order in
which events are fired, the behavior instead depends directly on values
contained in cells.

The use of cells to model behavior is the primary means by which Hoplon
applications mitigate [callback hell][callback-hell].

### Input cell counter example

In the following example .cljs.hl file, the `counter` cell is incremented, and
its value printed to the JavaScript console every time the button is clicked:

``` clojurescript
(page "index.html")

(def counter (cell 0))

(add-watch counter :log (fn [_ _ _ v] (.log js/console v)))

(html
  (head (title "Counter Example"))
  (body
    (button :click #(swap! counter inc) "Increment!")))
```

> Hoplon HTML constructor functions can take any jQuery event keyword and a
> callback as an attribute name/value pair. We leverage this in the above
> example to attach an anonymous callback that swaps `counter` every time the
> button's `:click` event is fired.

In this most simple example, `cell` could be substituted for `atom` and the
behavior would be identical. To really take advantage of cells, we must
introduce formula cells.

## Formula cells

Formula cells are like input cells and atoms in that they contain values. Unlike
input cells and atoms, their values cannot be directly modified with a call to
`swap!` or `reset!`.

Instead, the value of a formula cell is given by the **continuous application of
a function to other cells**. That is, a formula cell's value is the return value
of a function that's applied whenever its arguments change.

> ### *Point of clarification: lenses*
> 
> There *is* a hybrid formula/input cell, called a "lens" in Javelin parlance, which
> is something like a formula that *can* be modified. It's a kind of cell that
> specifies both how a value should be computed and how the input cells
> contributing to the value should be modified. 
>
> Lenses are also created with the `formula` function. For more on lenses, check
> out the [Javelin README][jh].

### Formula cell counter example

Here, we augment the counter example by adding a new *formula cell*, `even`. It
contains `true` or `false`, depending on whether or not `counter` is even:

``` clojurescript
(page "index.html")

(def counter (cell 0))

(def even ((formula even?) counter))

(add-watch counter (fn [_ _ _ v] (.log js/console v)))
(add-watch even (fn [_ _ _ v] (.log js/console v)))

(html
  (head (title "Counter Example"))
  (body
    (button :click #(swap! counter inc) "Increment!")))
```

### The `formula` function

The `even` cell is created with the `formula` function like this:

1. `(formula even?)` returns a function that should be passed the same number of
   arguments as `even?`.
1. `((formula even?) counter)` returns a formula cell, the value of which is
   governed by the continuous application of `even?` to `counter`'s value.
1. `(def even ((formula even?) counter))` assigns the formula cell to the global
   name `even`.

As a reference type like input cells and atoms, formula cells created with
`formula` can be dereferenced at any time.

The following code snippet would print the value of `even`, once, to the console:

```clojurescript
(.log js/console @even)
```

> Note: Dereferencing cells is useful when performing side-effects in callback
> functions, but in general should be avoided.

## Mapping cells to components

In the typical Hoplon application, cells form the "data layer" and components
form the "view layer".

Events produced by components contribute new values to cells, and in turn zero
or more components are updated.

This flow of activity can be thought of abstractly as a loop, but concretely, it
is not, because the occurrence of an event does not necessarily result in the
changing of a value in a cell.

Because the loop, in practice, is broken by one or more "event gaps", we can
consider the data flow unidirectional.

> Note: Javelin/cells make no effort to detect cyclical cell relationships. It's
> entirely possible to create cycles — and freeze the browser — by linking cells
> in a loop through a pair of add-watch calls. This almost never happens if
> you've sufficiently avoided dereferencing cells (see above) but is useful to
> know about regardless.

We've already seen how event callbacks can modify input cell values in their
callbacks. In this section we will examine how the values of cells are "mapped"
to components.

In particular, we will examine the three ways a cell value can influence the way a component looks:

1. Setting attributes
1. Appending text, a special case of appending children
1. Appending children components

### Setting attributes

// By default attributes can be cell-valued
// Demonstrate setting style attr based on formula cell?

### Appending text

// Show text macro

### Appending children

// for-tpl

### WIP WIP WIP WIP WIP WIP 

Watches are added to both `counter` and `even`, so that both the counter's value
and whether it's even or not are changed.

We are still only calling `swap!` on `counter`, and yet `even`'s value changes
in response to changes in `counter`.

By themselves, [components](#Components) can only describe the way a part of the
page should look at any one time. To manage the way the page should look and
behave over time, in response to events, Hoplon introduces *cells*.

Cells are provided by the [hoplon/javelin][hj] library and are usable in any
ClojureScript project. Cells are similar to the cells in spreadsheets, in that
they automatically and consistently propagate data dependency changes.

In Hoplon, cells are "wired" to components to create behaviors and workflows in
response to events.

The most important functions in Javelin are `cell` and `formula`. The most
important macros are `cell=` and `dosync`.

## Input cells

The `javelin.core/cell` function is used to create new "input" cells. Input
cells can do everything ClojureScript's native atoms can do. In addition, they
can contribute to the value of *formula cells*.

```
; Create a cell named x with an initial value of 0
(def x (cell 0)) 

; Increment the value of x
(swap! x inc)

; Set the value of x to 0
(reset! x 0)

; Print the new value of x every time it changes
(add-watch x :log (fn [_ _ _ v] (.log js/console v)))
```

Input cells are used to "collect" the values of events coming from the user or
server, such as clicks, key presses, or updates. In the callback functions that
these events trigger, new values are saved to one or more input cells with
`swap!` or `reset!`.

### Input cell counter e# Hoplon Overview

## Table of Contents

* [Introduction](#introduction)
  * [What's Hoplon?](#whats-hoplon)
  * [Using this document](#using-this-document)
  * [Basic development setup](#basic-development-setup)
    * [Install the Java Development Kit](#install-the-java-development-kit)
      * [Windows and Mac](#windows-and-mac)
      * [GNU/Linux](#gnulinux)
    * [Install Boot](#install-boot)
    * [Create a scratch project for experimenting](#create-a-scratch-project-for-experimenting)
* [Components](#components)
  * [HLisp](#hlisp)
    * [.cljs.hl file format](#cljshl-file-format)
    * [.cljs file format](#cljs-file-format)
      * [Generating HTML without .cljs.hl](#generating-html-without-cljshl)
      * [.cljs file with manual HTML](#cljs-file-with-manual-html)
    * [Relationship to HTML and prerender](#relationship-to-html-and-prerender)
  * [Custom Components](#custom-components)
    * [Component definition and invocation](#component-definition-and-invocation)
    * [Higher-order functions and components](#higher-order-functions-and-components)
    * [Component libraries](#component-libraries)
    * [`defelem` convenience macro](#defelem-convenience-macro)

contains `true` or `false`, depending on whether or not `counter` is even:

```
(page "index.html")

(def counter (cell 0))

(def even ((formula even?) counter))

(add-watch counter (fn [_ _ _ v] (.log js/console v)))
(add-watch even (fn [_ _ _ v] (.log js/console v)))

(html
  (head (title "Counter Example"))
  (body
    (button :click #(swap! counter inc) "Increment!")))
```

# Remotes

# Appendix A: Comparison of Components and Cells to React
# Appendix B: CQRS
# Appendix C: Alternative Backends

# FAQ

1. Routing?
1. Authentication?

# Glossary of terms, functions, macros, acronyms

| Term | Definition |
| --- | --- |
| `boot` | The [Boot](http://boot-clj.com/) command-line build tool, necessary to use Hoplon |
|`boot.properties`| Used to pin the versions of Clojure and Boot used on a per-project basis|
| `build.boot`| Clojure file loaded by `boot` automatically if present in the current directory unless the `-B` flag is passed.  Used to describe the build process for a particular project.|
| `cell` | `javelin.core/cell`, function, creates a new input cell: `(def n (cell 0))` |
| `cell=` | `javelin.core/cell=`, macro, creates a new formula cell `(def n+1 (cell= (inc n)))` |
| component | A ClojureScript function that returns an HTML element that can be embedded in a page.  Used to extend HTML by modularizing behaviors and abstracting over other components and HTML elements. |
| component constructor | Another term for "component", above. |
| `.cljs.hl` | The file extension used by Hoplon-syntax ClojureScript files.  May use the `page` macro instead of the `ns` macro at the top, and Javelin and HLisp functions are automatically referred and so don't need to be qualified.  e.g. `(h1 (p "foo"))` can be written instead of `(hoplon.core/h1 (hoplon.core/p "foo"))` and `(cell 1)` can be writte instead of `(javelin.core/cell 1)`.  Hoplon apps tend to start as a single `.cljs.hl` file for convenience, but evolve into one or more `.cljs.hl` files that depend on the functions in many more `.cljs` files.  The `hoplon` Boot task compiles `.cljs.hl` files into `.cljs` files suitable for consumption by the ClojureScript compiler.|
| ClojureScript | The [ClojureScript](http://clojurescript.org/) language and compiler, a dialect of [Clojure](http://clojure.org/) that targets the JavaScript platform. `.cljs.hl` files are compiled by the `hoplon` task into `.cljs` files that are converted into JavaScript by the ClojureScript compiler.|
|`defelem`|`hoplon.core/defelem`, macro, convenience macro for creating components, or functions that return HTML objects.  Handles "boxing" attributes and children.  e.g. `(defelem example [attrs kids] {:attrs attrs, :kids kids})` when called like `(example :foo 1 :bar 2 (p "lol"))` returns `{:attrs {:foo 1, :bar 2}, :kids [#<[object HTMLParagraphElement]>]}`|
| `defc` | `javelin.core/defc`, macro, creates a new input cell `(defc n 0)` |
| `defc=` | `javelin.core/defc=`, macro, creates a new formula cell `(defc= n+1 (inc n))` |
| `formula`| `javelin.core/formula`, function, converts "normal" functions into functions of cells that participate in Javelin's graph of cells.  e.g. `(cell= (println x))` is equivalent to `((formula println) x)`.  `cell=` compiles into ClojureScript code that calls the `formula` function.  `formula` can be [used from JavaScript](http://adzerk.com/blog/2015/06/splint-functional-first-aid-jquery/).|
| Hoplon | The [Hoplon](http://hoplon.io/) Clojure and ClojureScript web framework |
| Javelin | The [Javelin](https://github.com/hoplon/javelin) ClojureScript library bundled with Hoplon |
| `page` | `hoplon.core/page`, macro, used at the top of `.cljs.hl` pages like `ns`, except declares HTML file to output instead of namespace |
| `prerender` | Task for converting Hoplon pages to static HTML |
| SPA | "Single-page Application", a browser-based application such as GMail that leverages the web browser as a rich client instead of as a hyperlinked document viewer.  Popular alternative to desktop apps since around when XMLHttpRequest/Ajax techniques entered the mainstream in 2007.  Hoplon was built specifically to build SPAs.|
| task | Or [Boot task](https://github.com/boot-clj/boot/wiki/Tasks), adds some capability to a boot-based project.  Tasks can be consumed as Clojure libraries, or tasks can be written and used in a single project's `build.boot` file.  The Hoplon "compiler" that converts `.cljs.hl` files to `.cljs` files is implemented and distributed as a Clojure library containing a boot task, the `hoplon` task.|

[bootclj]:       http://boot-clj.com/
[castra]:        https://github.com/hoplon/castra
[clj]:           http://clojure.org/
[cljs]:          http://clojurescript.org/
[clojars]:       https://clojars.org/
[closure]:       https://developers.google.com/closure/compiler/
[domnode]:       https://developer.mozilla.org/en-US/docs/Web/API/Node
[fp]:            https://en.wikipedia.org/wiki/Functional_programming
[hh]:            https://github.com/hoplon/hoplon
[hj]:            https://github.com/hoplon/javelin
[hlisp]:         https://github.com/hoplon/hoplon/blob/master/Design.md
[hof]:           https://en.wikipedia.org/wiki/Higher-order_function
[hoplon.corec]:  https://github.com/hoplon/hoplon/blob/master/src/hoplon/core.clj
[hoplon.core]:   https://github.com/hoplon/hoplon/blob/master/src/hoplon/core.cljs
[hoplon.io]:     http://hoplon.io/
[hoplon-lein]:   https://yogthos.net/posts/2016-06-06-WorkingWithHoplon.html
[hoplon.svg]:    https://github.com/hoplon/hoplon/blob/master/src/hoplon/svg.cljs
[lein]:          https://github.com/technomancy/leiningen
[mvn]:           https://maven.apache.org/
[perun]:         https://github.com/hashobject/perun
[phantomjs]:     http://phantomjs.org/
[seo]:           https://en.wikipedia.org/wiki/Search_engine_optimization
[spa]:           https://en.wikipedia.org/wiki/Single-page_application
[callback-hell]: http://callbackhell.com/
