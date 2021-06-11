Info lxc:

*     Debian 10
*     Non Privilegiato 

***

Features da attivare:

*     Nessuna

***

Comandi installazione:

1.      apt update -y && apt upgrade -y && reboot
1.      apt install -y mariadb-server
1.      apt install -y apache2 libapache2-mod-php php-xml php-cli php-cgi php-mysql php-mbstring php-gd php-curl php-zip
1.      mysql -u root -p 

***

#password del contenitore se volete cambiare
*       mysql_secure_installation

***




### inserire i seguenti comandi, un rigo per volta

***

1.      CREATE USER 'username'@'localhost' IDENTIFIED BY 'password';
1.      CREATE DATABASE IF NOT EXISTS nextcloud CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
1.      GRANT ALL PRIVILEGES ON nextcloud.* TO 'username'@'localhost';
1.      FLUSH PRIVILEGES;
1.      quit;

***

1.      wget https://download.nextcloud.com/server/releases/latest.tar.bz2
1.      tar -xjvf latest.tar.bz2
1.      rm -f latest.tar.bz2

  > chown -R www-data:www-data /var/www/html/nextcloud

  > chmod -R 755 /var/www/html/nextcloud


## collegarsi con http://ip-contenitore/nextcloud/
N.B potrebbero passare parecchi minuti prima che si possa accedere, stessa cosa anche dopo aver creato utenza admin nella configurazione