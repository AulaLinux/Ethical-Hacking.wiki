Cosas que podéis encontrar en esta wiki

* bWAPP: es una aplicación no segura diseñada para mejorar las habilidades de cualquiera interesado en la seguridad de sistemas y para descubrir y prevenir vulnerabilidades web.
* SQLMap: es una herramienta de test de penetración que automatiza el proceso de detección de vulnerabilidades mediante SQL injection.

Para los admins:
* Docker: Es la herramienta que utilizaremos para virtualizar la bWAPP y el SQLMap.

Para no tener que ejecutar los comandos de Docker cada vez, podemos hacer un alias de los programas anteriormente mencionados en el archivo `.bashrc` o en `.bash_aliases`
```
alias bwapp="docker run -d -p 80:80 raesene/bwapp"
alias sqlmap="doker run sqlmap"
``` 