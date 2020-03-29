## Contenitore lxc con base debian 10 privilegiato
 prima di avviarlo in option attivare nesting

rm /etc/nginx/sites-enabled/default
apt install -y certbot python-certbot-nginx
reboot
certbot certonly --nginx #(avrete le vostre chiavi fullchain e privkey per accedere in https)
  > portforwarding porte 80 e 443 verso vostro CT Apache
  
  > apt update -y && apt upgrade -y && reboot

  > dpkg-reconfigure tzdata #(selezionare continente e città)

  > apt install -y apache2

  > a2enmod proxy proxy_http proxy_ajp rewrite deflate headers proxy_balancer proxy_connect proxy_wstunnel remoteip

  > systemctl restart apache2 

  > apt install -y certbot python-certbot-apache

  > certbot certonly --apache #(avrete le vostre chiavi fullchain e privkey per accedere in https)

  > nano /etc/apache2/sites-available/proxmox.conf

  > copiare [esempio](https://github.com/Giancky79/proxmox/blob/master/proxmox_apache.conf) con A+ (da testare con [SSLLABS](https://www.ssllabs.com/ssltest/))

  > apachectl -t

  > a2ensite proxmox.conf

  > systemctl reload apache2 

  > lanciare 'certbot' nel terminale