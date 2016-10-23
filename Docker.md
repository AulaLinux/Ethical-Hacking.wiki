![](https://msopentech.com/wp-content/uploads/dockericon.png)  
Para usar las herramientas del hacking ético se ha optado por utilizar la virtualización mediante [Docker](https://www.docker.com/).  
Generalmente la bWAPP se suele virtualizar mediante softwares de virtualización como VirtualBox, pero estos consumen muchos recursos. Docker es una herramienta que nos permitirá virtualizar la bWAPP en un entorno aislado y seguro del host para poder realizar los ataques con toda seguridad y reconstruir el estado inicial con extrema facilidad y con relativamente poca consumición de recursos.

Por otra parte, Docker también permite sólo virtualizar algunos programas y aislar sus dependencias. Esto nos permite utilizar programas como SQLMap con un solo comando sin necesidad de instalarlo en el host.

Para utilizar Docker, primer habrá que instalarlo en los ordenadores del aula:
* [Instalación de Docker en Ubuntu](https://docs.docker.com/engine/installation/linux/ubuntulinux/)