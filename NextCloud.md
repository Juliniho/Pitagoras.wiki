### instalar repositorio
* yum -y install epel-release

### instalar mariadb custom MariaDB YUM repository entry for CentOS
[https://downloads.mariadb.org/mariadb/repositories/#mirror=digitalocean-ams&distro=CentOS&distro_release=centos7-amd64--centos7&version=10.4](https://downloads.mariadb.org/mariadb/repositories/#mirror=digitalocean-ams&distro=CentOS&distro_release=centos7-amd64--centos7&version=10.4)
* nano /etc/yum.repos.d/MariaDB.repo
<p># MariaDB 10.4 CentOS repository list - created 2019-07-14 08:04 UTC</p>
<p># http://downloads.mariadb.org/mariadb/repositories/</p>
<p>[mariadb]</p>
<p>name = MariaDB</p>
<p>baseurl = http://yum.mariadb.org/10.4/centos7-amd64</p>
<p>gpgkey=https://yum.mariadb.org/RPM-GPG-KEY-MariaDB</p>
<p>gpgcheck=1</p>
 
* sudo yum install MariaDB-server MariaDB-client

### iniciar servicio MDB
* sytemctl start mariadb.service
* sytemctl enable mariadb.service

### ayuda a implementar las recomendaciones de seguridad 
* mysql_secure_installation
1. intro (pass en blanco)
2. yes
3. 1234 0 root (pass nueva contraseña root)
4. confirma pass
> Cambiar la contraseña del usuario "root".<br />
> Deshabilitar el acceso remoto para el usuario "root".<br />
> Eliminar cuentas de usuario anónimas que pueden ingresar sin necesidad de una contraseña.<br />
> Eliminar la base de datos "test" (si existe), y todo privilegio que permita a cualquier usuario el acceso a bases de datos cuyos nombres comienzan con "test_".