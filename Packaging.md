According to the https://github.com/hoplon/boot-hoplon/commit/8ae0ee946a4308fc639c2c495a2ea37a8dbfcf10 commit, you should provide a manifest in Hoplon libraries packaged into jar files:

```
boot hoplon --manifest build-jar
```

This allows `boot-hoplon` to compile hoplon files together with the libraries.