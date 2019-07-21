[Nextcloud v.15 to Centos 7 edit 06/2019](https://docs.nextcloud.com/server/15/admin_manual/installation/php_72_installation.html)
* Operating System<br />	
`CentOS 7`<br />
* Database<br />	
`MySQL 5.x or MariaDB 5.5+ (recommended)`<br />
`Oracle Database 11g (only as part of an enterprise subscription)`<br />
`PostgreSQL 9/10`<br />
`SQLite (only recommended for testing and minimal-instances)`<br />
* Webserver<br />	
`Apache 2.4 with mod_php or php-fpm (recommended)`<br />
`nginx with php-fpm`<br />
`PHP Runtime`<br />
`7.0`<br />
`7.1`<br />
`7.2`<br />
`7.3`<br />

Updates SO<br />
`yum update -y`

install some dependencies and EPEL repository<br />
`yum install -y epel-release yum-utils unzip curl wget \ bash-completion policycoreutils-python mlocate bzip2`


### Apache<br />
`httpd -v `<br />
or see which is your versions<br />
`yum install -y httpd`<br />
Active as service<br />
`systemctl enable httpd.service`<br />
`systemctl start httpd.service`<br />



yum-config-manager repos --enable rhel-server-rhscl-7-eus-rpms
- habilitar el manager
yum-config-manager --enable remi-php72
yum -y install php


