Storage cells provide a way to implement client side persistent storage.

The protocol `IStorageBackend` can be extended by any custom type to create a new storage backend.

A default type is provided for convenience `StorageBackend`. This backend can be used with browser provided API's. The function `html-storage` wraps this backend with default behaviour, and allows developers to specify which browser API they would like to use.

The two provided backends are:
```
(defn local-storage
  [atom k & {:keys [ignore-existing]}]
  (html-storage atom js/localStorage k :ignore-existing ignore-existing))

(defn session-storage
  [atom k & {:keys [ignore-existing]}]
  (html-storage atom js/sessionStorage k :ignore-existing ignore-existing))
```
