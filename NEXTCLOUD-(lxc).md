## Contenitore lxc con base debian 10 

  > apt update -y && apt upgrade -y && reboot

  > apt install -y apache2 libapache2-mod-php mariadb-server php-xml php-cli php-cgi php-mysql php-mbstring php-gd php-curl php-zip unzip

  > systemctl restart apache2

  > mysql_secure_installation

  > mysql -u root -p

### inserire password registrata attraverso mysql_secure_installation

### inserire i seguenti comandi, un rigo per volta

***

  CREATE USER 'nome-utente'@'localhost' IDENTIFIED BY 'inserire-password';

  CREATE DATABASE nome-database;

  GRANT ALL ON nome-database.* TO 'nome-utente'@'localhost';
  
  FLUSH PRIVILEGES;

  \q

***

  > cd /tmp

  > wget https://download.nextcloud.com/server/releases/latest.zip -rP /tmp

  > unzip /tmp/latest.zip -d /var/www/html

  > cd /var/www/html

  > chown -R www-data:www-data nextcloud

  > chmod -R 755 nextcloud

  > rm -f /tmp/latest.zip

## collegarsi con http://ip-contenitore/nextcloud/