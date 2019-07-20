[Onlyoffice to Centos 7](https://helpcenter.onlyoffice.com/es/server/linux/document/linux-installation-centos.aspx)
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
## NGINX 
[official  the repository](http://nginx.org/en/linux_packages.html#RHEL-CentOS) 
sudo yum install yum-utils <br />
`[nginx-stable]`
`name=nginx stable repo`
`baseurl=http://nginx.org/packages/centos/$releasever/$basearch/`
`gpgcheck=1`
`enabled=1`
`gpgkey=https://nginx.org/keys/nginx_signing.key`

`[nginx-mainline]`
`name=nginx mainline repo`
`baseurl=http://nginx.org/packages/mainline/centos/$releasever/$basearch/`
`gpgcheck=1`
`enabled=0`
`gpgkey=https://nginx.org/keys/nginx_signing.key`

