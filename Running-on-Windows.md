A small change is needed for a project to run on Windows. (Note that this has been tested on Windows 10.) 
Add a line to boot.properties:
```
BOOT_EMIT_TARGET=no
```

With the next major release of Hoplon, this change will no longer be needed. But for right now backwards compatibility requires it.