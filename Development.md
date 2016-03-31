1. Open two terminals
2. In one terminal, go to local copy of hoplon, then 
```
boot watch speak build-jar
```
3. In another terminal, go to project that will use your modified version of hoplon, then 
```
boot -c hoplon dev
``` 
(replace `dev` with whatever task you want)