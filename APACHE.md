Info lxc:

*     Debian 10
*     Privilegiato 

***

Porte da aprire sul modem verso apache:     

*      80
*     443

***

Features da attivare:

*     Nesting

***

Comandi installazione:

1.     apt update -y && apt upgrade -y && reboot
1.     dpkg-reconfigure tzdata #(selezionare continente e città)
1.     apt install -y apache2
1.     a2enmod proxy proxy_http proxy_ajp rewrite deflate headers proxy_balancer proxy_connect proxy_wstunnel remoteip
1.     systemctl restart apache2 
1.     apt install -y certbot python-certbot-apache
1.     certbot certonly --apache #(avrete le vostre chiavi fullchain e privkey per accedere in https)
1.     a2dissite 000-default.conf
1.     systemctl reload apache2

***

Per creare ulteriori certificati:

*     certbot certonly --apache -d #<nome dominio> 

***

Configurazione tipo per Proxmox:

*     nano /etc/apache2/sites-available/proxmox.conf

***
       
[esempio](https://github.com/Giancky79/proxmox/blob/master/proxmox_apache.conf) con A+ (da testare con [SSLLABS](https://www.ssllabs.com/ssltest/))

***

1.      apachectl -t
1.      a2ensite proxmox.conf
1.      systemctl reload apache2 

***

Configurazione tipo per Home Assistant:

*     nano /etc/apache2/sites-available/hass.conf

***

[esempio](https://github.com/Giancky79/proxmox/blob/master/hass_apache.conf) con A+ (da testare con [SSLLABS](https://www.ssllabs.com/ssltest/))

***

1.      apachectl -t
1.      a2ensite hass.conf
1.      systemctl reload apache2
