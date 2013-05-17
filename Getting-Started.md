Get started with Hoplon by making some small, progressively more complex applications.

## Hello World

1. Create a new project directory.
```bash
$ mkdir -p hello/src/html && cd hello
```
2. Create a _project.clj_ file.
```clojure
(defproject hello-hoplon "0.1.0-SNAPSHOT"
  :plugins      [[tailrecursion/hoplon "0.1.0-SNAPSHOT"]]
  :dependencies [[tailrecursion/hoplon "0.1.0-SNAPSHOT"]])
```
3. Create a _src/html/index.html_ file.
```html
<html>
  <head>
  </head>
  <body>
    <script type="text/hoplon">
      (ns hello.index)
    </script>
    <h1>Hello World</h1>
  </body>
</html>
```
4. Compile application.
```bash
$ lein hoplon
```
5. Start up a simple HTTP server.
```bash
$ (cd resources/public && python -m SimpleHTTPServer 8000)
```
6. Be greeted by a computer: [http://localhost:8000](http://localhost:8000)