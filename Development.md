Open two terminals

In one terminal, go to local copy of hoplon, then 
```
boot watch speak build-jar
```
In another terminal, go to project that will use your modified version of hoplon, then 
```
boot -c hoplon dev
``` 
(replace `dev` with whatever task you want)