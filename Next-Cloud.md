  > apt install apache2 mariadb-server apt-transport-https -y

  > systemctl start apache2

  > systemctl enable apache2

  > systemctl start mariadb

  > systemctl enable mariadb

  > wget -q https://packages.sury.org/php/apt.gpg -O- | apt-key add -

  > echo 'deb https://packages.sury.org/php/ stretch main' | tee /etc/apt/sources.list.d/php.list

  > apt update

  > apt install libapache2-mod-php7.3 php7.3 php7.3-xml php7.3-curl php7.3-gd php7.3-cgi php7.3-cli php7.3-zip php7.3-mysql php7.3-zip php7.3-mbstring wget unzip -y

  > nano /etc/php/7.3/apache2/php.ini

***

memory_limit = 512M
upload_max_filesize = 200M
max_execution_time = 360
post_max_size = 200M
date.timezone = Continente/Capitale

***

mysql_secure_installation

mysql -u root -p

***

CREATE DATABASE nextclouddb;
CREATE USER 'nextcloud'@'localhost' IDENTIFIED BY 'inserire password';
GRANT ALL PRIVILEGES ON nextclouddb.* TO 'nextcloud'@'localhost';
FLUSH PRIVILEGES;
exit

***

nano /etc/apache2/sites-available/nextcloud.conf

***

<VirtualHost *:80>
   ServerAdmin admin@example.com
   DocumentRoot "/var/www/html/nextcloud"
   ServerName example.com

<Directory "/var/www/html/nextcloud/">
   Options MultiViews FollowSymlinks
   AllowOverride All
   Order allow,deny
   Allow from all
</Directory>

TransferLog /var/log/apache2/nextcloud_access.log
ErrorLog /var/log/apache2/nextcloud_error.log

</VirtualHost>

***


a2dissite 000-default

a2ensite nextcloud

systemctl restart apache2

mkdir /var/www/html/nextcloud

chown www-data:www-data /var/www/html/nextcloud

chmod 750 /var/www/html/nextcloud

mkdir -p /var/nextcloud/data

chown www-data:www-data /var/nextcloud/data

chmod 750 /var/nextcloud/data

cd  /var/www/html/nextcloud

wget https://download.nextcloud.com/server/installer/setup-nextcloud.php

chown www-data:www-data setup-nextcloud.php

## Potete collegarvi e configurare attraverso http://ip-contenitore/setup-nextcloud.php