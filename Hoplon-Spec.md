Hoplon supports `clojure.spec`, including `defelem` and all DOM-Template Macros.

# Runtime Specs
Hoplon optionally supports `run-time` specs. These specs can be used to validate and diagnose data which is passed to attributes.

To use runtime specs, enable them within your Hoplon Page.
```clojure
(hoplon.googl-spec/spec!)  ; if you use the goog provider
(hoplon.jquery-spec/spec!) ; if you use the jquery provider
```

Create `run-time` specs by implementing the `hoplon.spec/do!` and `hoplon.spec/on!` [multi-specs](https://clojure.org/guides/spec#_multi_spec). No changes are needed to attribute providers.

# Production
For production builds, you should not require neither `hoplon.googl-spec` nor `hoplon.jquery-spec` because it will increase your build size even if you do not use any function in there.