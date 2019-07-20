[Onlyoffice to Centos 7 edit 06/2019](https://helpcenter.onlyoffice.com/es/server/linux/document/linux-installation-centos.aspx) <br />
# Centos 7
* Procesador procesador de doble núcleo con una frecuencia de reloj de 2 GHz o superior
* RAM 2 GB or more <br />
* HDD at least 40 GB of free space <br />
* Requisitos adicionales at least 4 GB of swap <br />
* OS RHEL 7 or CentOS 7 <br />
* Additional requirements <br />
* PostgreSQL: version 9.1 or later <br />
* NGINX: version 1.3.13 or later <br />
* Node.js: version 8.12.0 <br />
* Redis <br />
* RabbitMQ <br />
### NGINX 
[official  the repository](http://nginx.org/en/linux_packages.html#RHEL-CentOS) <br />
`sudo yum install yum-utils` <br />
`edit /etc/yum.repos.d/nginx.repo and add this` <br />
> [nginx-stable] <br />
> name=nginx stable repo <br />
> baseurl=http://nginx.org/packages/centos/$releasever/$basearch/ <br />
> gpgcheck=1 <br />
> enabled=1 <br />
> gpgkey=https://nginx.org/keys/nginx_signing.key <br />

> [nginx-mainline] <br />
> name=nginx mainline repo <br />
> baseurl=http://nginx.org/packages/mainline/centos/$releasever/$basearch/ <br />
> gpgcheck=1 <br />
> enabled=0 <br />
> gpgkey=https://nginx.org/keys/nginx_signing.key <br />

`sudo yum-config-manager --enable nginx-mainline` <br />
`sudo yum install nginx`<br /><br />
`see the configuration in /etc/nginx/nginx.conf` <br />
