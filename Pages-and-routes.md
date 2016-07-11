Hoplon provides two means of exposing navigation in your application:

- Pages
- Route cells

## Pages

Hoplon provides a `page` macro that will compile a static `.html` file that supports DOM creation using regular Hoplon functions.

For example:

````clojure
; Inside index.cljs.hl
(page "index.html")

(html
  (head ...)
  (body (div "Hello world!"))
````

After compiling Hoplon with Boot, there will be an `index.html` file available with a DOM managed by Hoplon inside.
