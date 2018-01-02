Storage cells provide a way to implement client side persistent storage.

For example, to create a local storage cell:
```
(defc my-storage nil)

(local-storage my-storage :my-key)
```

This will bind the value of my-storage using a lookup key `:my-key`. You can optionally pass `:ignore-existing true` to ignore the current storage data.

Hoplon provides a few storage providers built-in; `local-storage` and `session-storage`.

These storage providers extend `html-storage` which accepts any browser storage API as it's backend.

Under the hood, `html-storage` creates an instance of `StorageBackend` which is a generic record for use with browser storage API's and implements the `IStorageBackend` protocol.
