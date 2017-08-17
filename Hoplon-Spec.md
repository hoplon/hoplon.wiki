Hoplon supports `clojure.spec` since `7.1.0-SNAPSHOT`, including `defelem` and all DOM-Template Macros.

# Macro Specs
Macro specs are run at `build-time` which helps to prevent issues from reaching your users and eases fixing trivial errors. This is done automatically and nothing is needed to use this feature.

Create `build-time` specs with the `hoplon.spec` namespace. This namespace provides all the specs for `defelem` and DOM-Template Macros.

# Runtime Specs
Hoplon also optionally supports `run-time` specs. These specs can be used to validate and diagnose data which is passed to attributes.

To use runtime specs, enable them within your Hoplon Page.
```clojure
(hoplon.core/spec!)
```

Create `run-time` specs by implementing the `hoplon.spec/do!` and `hoplon.spec/on!` [multi-specs](https://clojure.org/guides/spec#_multi_spec). No changes are needed to attribute providers.