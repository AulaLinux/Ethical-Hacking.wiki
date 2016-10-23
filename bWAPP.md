![](http://3.bp.blogspot.com/-lumxPpRaBgs/UPxNyx_l-aI/AAAAAAAAAUM/dK3OPdV6Qe8/s1600/logo.png)

> bWAPP, or a buggy web application, is a free and open source deliberately insecure web application.

> It helps security enthusiasts, developers and students to discover and to prevent web vulnerabilities.
bWAPP prepares one to conduct successful penetration testing and ethical hacking projects.
What makes bWAPP so unique? Well, it has over 100 web vulnerabilities!  
It covers all major known web bugs, including all risks from the OWASP Top 10 project.  
bWAPP is a PHP application that uses a MySQL database. It can be hosted on Linux, Windows and Mac with Apache/IIS and MySQL. It can also be installed with WAMP or XAMPP.

>bWAPP is for educational purposes. Education, the most powerful weapon which we can use to change the world.   Have fun with this free and open source project!

>Cheers, Malik Mesellem

### Ejecutar la bWAPP

```
$ docker run -d -p 80:80 raesene/bwapp
```
Abrir el navegador e ir a

`localhost/install.php` y a `locahost/login.php`

* [raesene/bwapp](https://hub.docker.com/r/raesene/bwapp/)

Finalmente deberíamos ver algo así en login.php:
![](https://www.vulnhub.com/media/img/entry/bee-box_v1.4-1.png)
