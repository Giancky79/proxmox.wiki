### Info:

1. Debian 10
1. Privilegiato

Features da attivare:

1. Nesting
***

Comandi da lanciare

1. portforwarding porte 80 e 443 verso vostro CT Apache
1. apt update -y && apt upgrade -y && reboot
1. dpkg-reconfigure tzdata #(selezionare continente e città)
1. apt install -y apache2
1. a2enmod proxy proxy_http proxy_ajp rewrite deflate headers proxy_balancer proxy_connect proxy_wstunnel remoteip
1. systemctl restart apache2 
1. apt install -y certbot python-certbot-apache
1. certbot certonly --apache #(avrete le vostre chiavi fullchain e privkey per accedere in https)
1. a2dissite 000-default.conf
1. systemctl reload apache2
1. nano /etc/apache2/sites-available/proxmox.conf

  > copiare [esempio](https://github.com/Giancky79/proxmox/blob/master/proxmox_apache.conf) con A+ (da testare con [SSLLABS](https://www.ssllabs.com/ssltest/))

  > apachectl -t

  > a2ensite proxmox.conf

  > systemctl reload apache2 

## Per creare ulteriori certificati

  > certbot certonly --apache -d #<nome dominio> 