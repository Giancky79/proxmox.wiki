Info:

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
1.     apt install -y certbot python-certbot-nginx
1.     reboot
1.     certbot certonly --nginx #(avrete le vostre chiavi fullchain e privkey per accedere in https)
1.     systemctl status nginx #(se segna active in verde proseguite, altrimenti avete sbagliato)

### Indicazioni per proxmox

  > nano /etc/nginx/conf.d/proxmox.conf

  > copiare codice [Proxmox](https://github.com/Giancky79/proxmox/blob/master/proxmox_nginx.conf) 

### Indicazioni per un indirizzo con più destinazioni (ricordarsi di attivare i percorsi certificati solo dopo averli creati e salvato il file)
  
  > nano /etc/nginx/conf.d/diverse_destinazioni.conf

  > copiare codice [Un indirizzo per più destinazioni](https://github.com/Giancky79/proxmox/blob/master/multi_sites.conf)

  > nginx -t (se "ok", potete proseguire)

  > systemctl restart nginx

### Il rinnovo è automatico, per controllare se è stato creato il relativo cron

 > systemctl list-timers

### Per testare che il rinnovo vada a buon fine
 
 > certbot renew --dry-run

### Provate a collegarvi con dominio-scelto, se correttamente configurato benvenuti in proxmox