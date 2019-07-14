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
