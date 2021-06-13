Info lxc:

*     Debian 10
*     Non Privilegiato 

***

Features da attivare:

*     Nessuna

***

Comandi installazione:

1.      apt update -y && apt upgrade -y && reboot
1.      apt install -y mariadb-server apache2 libapache2-mod-php php-xml php-cli php-cgi php-mysql php-mbstring php-gd php-curl php-zip
1.      mysql -u root -p 

***

Nessuna password, se volete renderlo più sicuro
*       mysql_secure_installation

***

Configurazione MariaDB:

***

1.      CREATE USER 'username'@'localhost' IDENTIFIED BY 'password';
1.      CREATE DATABASE IF NOT EXISTS nextcloud CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
1.      GRANT ALL PRIVILEGES ON nextcloud.* TO 'username'@'localhost';
1.      FLUSH PRIVILEGES;
1.      quit;

***

Comandi per scaricare nextcloud:

1.      wget https://download.nextcloud.com/server/releases/latest.tar.bz2
1.      tar -xjvf latest.tar.bz2 -C /var/www/nextcloud
1.      rm -f latest.tar.bz2
1.      chown -R www-data:www-data /var/www/nextcloud
1.      nano /etc/php/7.3/apache2/php.ini

***
        memory_limit = 512M
        upload_max_filesize = 500M
        post_max_size = 500M
        max_execution_time = 300
        date.timezone = Europe/Rome
***

1.      nano /etc/apache2/sites-available/nextcloud.conf

***

    Alias /nextcloud "/var/www/nextcloud/"

    <Directory /var/www/nextcloud/>
      Options +FollowSymlinks
      AllowOverride All

      <IfModule mod_dav.c>
        Dav off
      </IfModule>

     SetEnv HOME /var/www/nextcloud
     SetEnv HTTP_HOME /var/www/nextcloud

    </Directory>
    ErrorLog ${APACHE_LOG_DIR}/nextcloud_error_log
    CustomLog ${APACHE_LOG_DIR}/nextcloud_access_log common

***

1.      a2ensite nextcloud.conf
1.      a2dissite 000-default.conf
1.      systemctl reload apache2
1.      systemctl restart apache2
1.      systemctl enable apache2 mariadb

## collegarsi con http://ip-contenitore/nextcloud/
N.B potrebbero passare parecchi minuti prima che si possa accedere, stessa cosa anche dopo aver creato utenza admin nella configurazione