### Container lxc con template Debian 10

  > apt update -y && apt upgrade -y && reboot

  > apt install -y apache2 libapache2-mod-php mariadb-server php-xml php-cli php-cgi php-mysql php-mbstring php-gd php-curl php-zip unzip

  > systemctl restart apache2

  > mysql_secure_installation

  > mysql -u root -p

***

CREATE DATABASE nome-database;
CREATE USER 'nome-utente'@'localhost' IDENTIFIED BY 'inserire-password';
GRANT ALL PRIVILEGES ON nome-database.* TO 'nome-utente'@'localhost';
FLUSH PRIVILEGES;
exit

***

  > cd /tmp

  > wget https://download.nextcloud.com/server/releases/nextcloud-16.0.4.zip

  > cd /var/www/html

  > unzip /tmp/nextcloud-16.0.4.zip

  > chown -R www-data:www-data nextcloud

  > chmod -R 755 nextcloud

  > rm -f /tmp/nextcloud-16.0.4.zip

## collegarsi con http://ip-contenitore/nextcloud/
