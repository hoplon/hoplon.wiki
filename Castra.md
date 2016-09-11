# Showing Server Errors
Castra captures server-side errors and passes them up to the client in the `error` arg. To see the trace in the browser console, just add something like in your .hl page:
```clojure
(cell= (when rpc/error (println (.-serverStack rpc/error))))
```

where `rpc/error` is defined in your `rpc.cljs` file.
```clojure
(ns foo.rpc ...)
(defc error)
```
