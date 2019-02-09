### Login como root mysql, acceso a root mysql(porque va por socket)
1. sudo mysql -u root -p
2. use mysql
3. update user set authentication_string=PASSWORD("root") where user = 'root'; 
4. select user, plugin from user;
5. update user set plugin="mysql_native_password" where user = "root";
6. flush privileges;


fuentes : https://www.odooerpcloud.com/blog/blog-1