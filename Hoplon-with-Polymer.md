# Polymer

Building a Hoplon page using Polymer components is a slight deviation from the usual Hoplon app.

## Index Page

Instead of using the default compiled index.html file we supply our own. This is done by using `hiccup` to serve a static index file which loads the base Polymer library using `silicone` a wrapper library for Hoplon.

> The usual Hoplon app

```clojure
(c/defroutes app-routes
  (c/GET "/" req (response/content-type (response/resource-response "index.html") "text/html") )
  (route/resources "/" {:root ""}))
```


> Polymer Hoplon app

```clojure
(c/defroutes app-routes
  (c/GET "/" req (hiccup/html [:head (silicone/import-polymer "bower_components")]
                              [:body [:script {:type "text/javascript" :src "index.html.js"}]]))
  (route/resources "/" {:root ""}))
```

Once this is has been updated we can now load groups of Polymer Elements into our Hoplon page `index.cljs.hl` and use them from the `silicone` library.

```clojure
(:require [silicone.iron  :as iron]
          [silicone.paper :as paper]
          [silicone.neon  :as neon])

(html {:lang "en"}
  (head
    (iron/import-elements)
    (paper/import-elements)
    (neon/import-elements))
  (body
    (paper/paper-drawer-panel
      (paper/paper-header-panel))))
```