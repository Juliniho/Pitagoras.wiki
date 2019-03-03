* yum -y openldap-servers openldap-clients migrationtools  :Instalardesde el repositorio  
* rpm -q openldap-servers :verificar si esta instalado
* etc/openldap/slapd.d/cn\=config/ : vamos con cd hasta el directorio para hacer una copia seguridad fichero 
  configuracion LDAP "olcDatabase={2}hdb.ldif" por "olcDatabase={3}hdb.ldif" , se puede ver con cat o nano, que es la 
  plantilla de configuracion
* cp "olcDatabase={2}hdb.ldif" "olcDatabase={3}hdb.ldif" :creando copia del archivo
* ll : listamos el direcctorio y observamos permisos que tenemos
* 
* 