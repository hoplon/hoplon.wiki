Need server-side push? [Sente](https://github.com/ptaoussanis/sente) 
supports web sockets with an async channel-based api in place of Castra. The 
[ws-simple](https://github.com/hoplon/demos/tree/master/ws-simple) and
[ws-contacts](https://github.com/hoplon/demos/tree/master/ws-contacts) 
demos show how it is done. 
We will cover two critical points below.

The first thing to note in the [build.boot file](https://github.com/hoplon/demos/blob/master/ws-simple/build.boot) is that we are using [http-kit](https://github.com/http-kit/http-kit) in place of ring, as ring does not support web sockets. This is practically a drop-in replacement. Making it even easier, boot-http directly supports http-kit:

```
    (serve
      :handler 'app.random/app
      :reload true
      :port 8000
      :httpkit true
      :init 'strap/jetty-init)
```

The documentation for sente is pretty clear, but there is one point which could use a bit more clarity.
Sente provides a lot of flexibility as to how to identify the target of a server-side push. In the ws-simple
[handler file](https://github.com/hoplon/demos/blob/master/ws-simple/src/app/handler.clj) we take the simple
way out and use the client id which is included in messages from the client. To this end we have a function
which extracts the client id from an incoming message:

```
(defn mkuid [x]
  (let [cid (:client-id x)]
    cid))
```

We then pass this function to sente when creating the channel socket:

```
(sente/make-channel-socket! sente-web-server-adapter {:user-id-fn mkuid})
```

See also [Clojure Tiples](https://github.com/tiples).