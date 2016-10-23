![](http://2.bp.blogspot.com/-S1FogP-FGtA/UP1PM5bW_QI/AAAAAAAAAc0/Mm8AWihAlz4/s1600/sqlmap.png)
>sqlmap is an open source penetration testing tool that automates the process of detecting and exploiting SQL injection flaws and taking over of database servers.

El [Dockerfile](https://github.com/AulaLinux/Ethical-Hacking/blob/master/Dockerfile) que se encuentra en este repositorio es para el SQLMap.

Para usarlo nos situamos en el directorio del Dockerfile y en la terminal ponemos 
```
docker build -t sqlmap .
```
y posteriormente 
```
docker run sqlmap <ARGS>
```

* [SQLMap Wiki](https://github.com/sqlmapproject/sqlmap/wiki/Usage)

## Ejercicios SQLMap

* [sqlmap hacking tutorial](http://www.binarytides.com/sqlmap-hacking-tutorial/)
