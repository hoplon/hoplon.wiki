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

### Template Differences

The above applies to the hoplon template. But when using the hoplon-castra template, you should only add that one line to the boot.properties file and leave the call to server in the build-boot file unmodified.
