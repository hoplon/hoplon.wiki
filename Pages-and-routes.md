Hoplon provides two means of exposing navigation in your application:

- Pages
- Route cells

## Pages

Hoplon provides a `page` macro that will compile a static `.html` file that supports DOM creation using regular Hoplon functions.

For example:

````clojure
; Inside hl/index.cljs.hl
(page "index.html")

(html
  (body (div "Hello world!"))
; Outputs <html><body><div>Hello world!</div></body></html>
````

After compiling Hoplon with Boot, there will be an `index.html` file available with a DOM managed by Hoplon inside.

The `page` macro also sets up namespaces for Hoplon and Javelin so that cells and DOM functions can be called directly.

Many people prefer to use regular `.cljs` files as this generally has better IDE support and can aid in organisation for larger apps. The `page` macro supports namespaces like a regular `ns` so the following is possible to achieve the same output as above:

````clojure
; Inside hl/index.cljs.hl
(page "index.html"
  (:require [app.dom]))

(html
  (body (app.dom/hello-world)
  
; Inside cljs/app/dom.cljs
(ns app.dom
  (:require [hoplon.core :as h]))

(defn hello-world [] (h/div "Hello world!"))
````