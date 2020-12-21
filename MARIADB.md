mysql -u root -p #per creare password accesso

mysql -u root #per accedere volte successive

MariaDB> create database nome_database;

MariaDB> grant all privileges on nome_database.* TO 'nome_utente'@'localhost' identified by 'PASSWORD';

MariaDB> flush privileges;

show grants for 'nome_utente'@'localhost';

mysql> SHOW DATABASES;

mysql> SELECT host, user FROM mysql.user;

mysql> SELECT User FROM mysql.user;

mysql> DROP DATABASE nome_database