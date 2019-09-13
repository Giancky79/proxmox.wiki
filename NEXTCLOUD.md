  > apt install apache2 libapache2-mod-php mariadb-server php-xml php-cli php-cgi php-mysql php-mbstring php-gd php-curl php-zip

  > wget -q https://packages.sury.org/php/apt.gpg -O- | apt-key add -

  > echo 'deb https://packages.sury.org/php/ stretch main' | tee /etc/apt/sources.list.d/php.list

  > apt update

  > systemctl restart apache2

  > mysql_secure_installation

  > mysql -u root -p

***

CREATE DATABASE (scrivere nome database);
CREATE USER '(nome utente)'@'localhost' IDENTIFIED BY 'inserire password';
GRANT ALL PRIVILEGES ON (nome database).* TO '(nome utente)'@'localhost';
FLUSH PRIVILEGES;
exit

***
