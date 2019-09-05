`````
http://nginx.org/en/linux_packages.html

#### Comando restart configuraccion ssl apache centos
restorecon -RvF /etc/pki

#### Certificadora
/var/www/html/nextcloud/data/files_external/rootcerts.crt

gpupdate /force.

secureboot disabled
UEFI both
boot order lock enable

sin internet conf dns
/etc/resolv.conf poner 8.8.8.8

commandos
cp -a html/\. /var/www/GLPI-9.4/

windows help::
aplicaciones borrosas: configuracion avanzada de escala "activar"

validacion de credenciales

IP: 192.168.2.197
Usuario: sigma1
Pass: sigma123
J:\Tecnologia\Software
\\vntsig3


J:\Temporal\aara\temp

OCS - GPLI 192.168.92.47
http://vcmdb.sigmaaie.org
http://vcmdb.sigmaaie.org/plugins/fusioninventory
/usr/share/ocsinventary-reports/ocsreports/downloads
sigma123
mariadb root sigma123 (GLPITP)
glpi/glpi para la cuenta de administrador
tech/tech para la cuenta de técnico
normal/normal para la cuenta normal
post-only/postonly para la cuenta de sólo lectura
/usr/bin/php /var/www/html/front/cron.php &>/dev/null
ruta log del cron:: /var/log/syslog 
ayuda cron :: https://www.linuxito.com/gnu-linux/nivel-alto/245-resolver-errores-en-cron



client

configserver linux :
nano /etc/fusioninventory/agent.cfg
http://servername/glpi/plugins/fusioninventory/front/plugin_fusioninventory.communication.php
run -> fusioninventory-agent


C:\software\FusionInventory-Agent

barcode
/var/www/html/vendor/zendframework/zend-cache/autoload
/var/www/html/vendor/autoload.php



GLPI 192.168.92.8 ahora OCS
Checking for Apache::DBI PERL module...
Found that PERL module Archive::Zip is available.
glpi.sigmaaie.org
Address:  192.168.92.8



PSExec \\sigmaaie112 -u sigmaaie112\Administrador -i -d C:\software\instalacion_desatendida\Install_fusionInventory.bat

Nextcloud
DNS : naaa
IP: 192.168.2.74
Usuario: root
Contraseña: sigma123
CentOS 7 limpio y actualizado.

OnlyOffice
onlyoffice.sigmaaie.org 
192.168.2.197
usu: sigma1
pass: sigma123
web ayuda:
https://helpcenter.onlyoffice.com/ONLYOFFICE-Editors/ONLYOFFICE-Spreadsheet-Editor/HelpfulHints/KeyboardShortcuts.aspx


tail -500f error_log
tail -500f nextcloud.log
/mnt/sdrive


Comandos Basicos RED :::
ip link show :: mostar el estado de enlace de todas las interfaces.

ifup eth0 :: activar una interface ‘eth0’.

echo “1” > /proc/sys/net/ipv4/ip_forward  :: activar el recorrido ip.

dhclient eth0   :: activar la interface ‘eth0’ en modo dhcp.

cd /etc/sysconfig/network-scripts/[name ex:ifcfg-enp0s3] : configuracion de el alta de la interface en CentOS 7 server, edit campo ONBOOT=on dentro del fichero config.

DNS inmutable
chattr +i /etc/resolv.conf

ver centos 7 puertos abiertos
yum install lsof
lsof -i -P -n
yum install net-tools
utlizar el netstat

Linux comandos
ssh:: 
sudo chkconfig sshd on "activa las conexiones"

Active directory
#info
C:\Users\jdca>net user syav /domain
`````