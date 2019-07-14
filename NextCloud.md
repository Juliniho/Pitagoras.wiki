### instalar repositorio
yum -y install epel-release

### instalar mariadb custom MariaDB YUM repository entry for CentOS
[https://downloads.mariadb.org/mariadb/repositories/#mirror=digitalocean-ams&distro=CentOS&distro_release=centos7-amd64--centos7&version=10.4](https://downloads.mariadb.org/mariadb/repositories/#mirror=digitalocean-ams&distro=CentOS&distro_release=centos7-amd64--centos7&version=10.4)
nano /etc/yum.repos.d/MariaDB.repo
<p># MariaDB 10.4 CentOS repository list - created 2019-07-14 08:04 UTC</p>
# http://downloads.mariadb.org/mariadb/repositories/
[mariadb]
name = MariaDB
baseurl = http://yum.mariadb.org/10.4/centos7-amd64
gpgkey=https://yum.mariadb.org/RPM-GPG-KEY-MariaDB
gpgcheck=1</tag>
 