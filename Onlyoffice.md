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

### NODE
if you want delete <br />
`yum remove nodejs`<br />
`rm -rf bin/node bin/node-waf include/node lib/node lib/pkgconfig/nodejs.pc share/man/man1/node`<br />
`rm -rf /usr/local/{lib/node{,/.npm,_modules},bin,share/man}/npm*`<br />
install, sometimes is necesary reboot<br />
`wget https://nodejs.org/dist/v8.12.0/node-v8.12.0-linux-x64.tar.gz` <br />
`tar --strip-components 1 -xzvf node-v* -C /usr/local`<br />

### NGINX 
[official  the repository](http://nginx.org/en/linux_packages.html#RHEL-CentOS) <br />
`yum -y install yum-utils` <br />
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

`yum-config-manager --enable nginx-mainline` <br />
`yum -y install nginx`<br /><br />
`see the configuration in /etc/nginx/nginx.conf` <br />
> user                    nginx;<br />
> worker_processes      1;<br />
> error_log             /var/log/nginx/error.log warn;<br />
> pid                   /var/run/nginx.pid;<br />
> events {<br />
>   worker_connections  1024;<br />
> }<br />
> http {<br />
>   include             /etc/nginx/mime.types;<br />
>   default_type        application/octet-stream;<br />
>   log_format          main  '$remote_addr - $remote_user [$time_local] "$request" '<br />
>                             '$status $body_bytes_sent "$http_referer" '<br />
>                             '"$http_user_agent" "$http_x_forwarded_for"';<br />
>   access_log          /var/log/nginx/access.log  main;<br />
>   sendfile            on;<br />
>   #tcp_nopush         on;<br />
>   keepalive_timeout   65;<br />
>   #gzip               on;<br />
>   include             /etc/nginx/conf.d/*.conf;<br />
> }<br />

`yum -y install epel-release` <br />

### PostgreSQL
Install Repo RPM <br /> 
`yum -y install https://download.postgresql.org/pub/repos/yum/reporpms/EL-7-x86_64/pgdg-redhat-repo-latest.noarch.rpm`<br />
`yum -y install postgresql11`<br />
`yum -y install postgresql11-server`<br />

Optionally initialize the database and enable automatic start <br />
`/usr/pgsql-11/bin/postgresql-11-setup initdb`<br />
`systemctl enable postgresql-11`<br />
`systemctl start postgresql-11`<br />
`chkconfig postgresql-11 on`<br />

Turn on the 'trust' authentication method for IPv4 and IPv6 localhost <br />
`edit /var/lib/pgsql/11/data/pg_hba.conf`<br />
Find the host all all 127.0.0.1/32 ident string and replace it with the following one:<br />
> host    all             all             127.0.0.1/32            trust<br />

Then find the host all all ::1/128 ident string and replace it with the following one:<br />
> host    all             all             ::1/128                 trust<br />

`service postgresql-11 restart`<br />

Create the PostgreSQL database and user
`cd /tmp`<br />
`sudo -u postgres psql -c "CREATE DATABASE onlyoffice;"`<br />
`sudo -u postgres psql -c "CREATE USER onlyoffice WITH password 'onlyoffice';"`<br />
`sudo -u postgres psql -c "GRANT ALL privileges ON DATABASE onlyoffice TO onlyoffice;"`<br />

### Redis
`yum -y install redis`<br />
`service redis start`<br />
`systemctl enable redis`<br />

### RabbitMQ
`yum -y install rabbitmq-server`<br />
`service rabbitmq-server start`<br />
`systemctl enable rabbitmq-server`<br />

### Install onlyoffice document server
install Repo RPM <br />
`yum -y install https://download.onlyoffice.com/repo/centos/main/noarch/onlyoffice-repo.noarch.rpm`<br />
see the version P.e <br />
`yum install onlyoffice-documentserver`<br />
Reinstall is necesary one clean <br />
`yum --enablerepo=onlyoffice clean metadata`<br />

* Run dependent services and enable start of them on boot:<br />
`service supervisord start`<br />
`systemctl enable supervisord`<br />
`service nginx start`<br />
`systemctl enable nginx`<br />

* Configuring Document Server<br />
run script<br />
`documentserver-configure.sh`<br />

> For PostgreSQL:<br />
> Host: localhost<br />
> Database: onlyoffice<br />
> User: onlyoffice<br />
> Password: onlyoffice<br />

> For Redis:<br />
> Host: localhost<br />

> For RabbitMQ:<br />
> Host: localhost<br />
> User: guest<br />
> Password: guest<br />

* Add rules firewall<br />
`firewall-cmd --zone=public --add-port=80/tcp --permanent`<br />
`firewall-cmd --zone=public --add-port=443/tcp --permanent`<br />
`firewall-cmd --reload`<br />
Check<br />
`firewall-cmd --list-all`<br />

* disable SElinux<br />
`edit /etc/selinux/config `<br />
`SELINUX=disabled`<br />
ckeck SELinux<br />
`sestatus`<br />






 