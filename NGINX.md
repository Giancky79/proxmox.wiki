Info lxc:

*     Debian 10
*     Privilegiato

***

Porte da aprire sul modem verso nginx: 

*      80
*     443

***

Features da attivare:

*     Nessuno

***

Comandi da lanciare:
  
1.     apt update -y && apt upgrade -y && reboot

1.     dpkg-reconfigure tzdata #(selezionare continente e città)

1.     apt install -y nginx

1.     rm /etc/nginx/sites-enabled/default

1.     apt install -y certbot python-certbot-nginx && reboot

1.     certbot certonly --nginx #(avrete le vostre chiavi fullchain e privkey per accedere in https)

***

Per creare ulteriori certificati:

*     certbot certonly --nginx -d #<nome dominio> 

***

Configurazione tipo per Proxmox:

*     nano /etc/nginx/conf.d/proxmox.conf

***

[esempio](https://github.com/Giancky79/proxmox/blob/master/proxmox_nginx.conf) con A+ (da testare con [SSLLABS](https://www.ssllabs.com/ssltest/))

***

1.      nginx -t (se "ok", potete proseguire)
1.      systemctl restart nginx       

***

Configurazione tipo per Home Assistant:

*       nano /etc/nginx/conf.d/hass_core.conf

[esempio](https://github.com/Giancky79/proxmox/blob/master/hass_nginx.conf) con A+ (da testare con [SSLLABS](https://www.ssllabs.com/ssltest/))


***

1.      nginx -t (se "ok", potete proseguire)
1.      systemctl restart nginx

***

Configurazione tipo Home Assistant Core:

*       nano /etc/nginx/conf.d/hass_core.conf

[esempio](https://github.com/Giancky79/proxmox/blob/master/hass_core_nginx.conf) con A+ (da testare con [SSLLABS](https://www.ssllabs.com/ssltest/))


***

1.      nginx -t (se "ok", potete proseguire)
1.      systemctl restart nginx

***

Il rinnovo è automatico, per controllare se è stato creato il relativo cron:

*      systemctl list-timers

***

Per testare se il rinnovo andrà a buon fine:
 
*     certbot renew --dry-run
