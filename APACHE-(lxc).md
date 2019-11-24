## Contenitore lxc con base debian 10 privilegiato
 prima di avviarlo in option attivare nesting

  > portforwarding porte 80 e 443 verso vostro CT Apache
  
  > apt update -y && apt upgrade -y && reboot

  > dpkg-reconfigure tzdata #(selezionare continente e città)

  > apt install -y apache2

  > apt install -y certbot python-certbot-apache

  > certbot certonly --apache