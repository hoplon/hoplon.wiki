There are two changes that need to be made to a project for it to run on Windows. (Note that this has been tested on Windows 10.) First, a change is needed in build.boot. Change the function call
```
(serve :port 8000)
```
to
```
(serve :port 8000 :init-params {"org.eclipse.jetty.servlet.Default.useFileMappedBuffer" "false"})
```

Second, add a line to boot.properties:
```
BOOT_EMIT_TARGET=no
```
