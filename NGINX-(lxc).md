Info:

*      Debian 10
*      Privilegiato

## Contenitore lxc con base debian 10 privilegiato

  > portforwarding porte 80 e 443 verso vostro CT Nginx
  
  > apt update -y && apt upgrade -y && reboot

  > dpkg-reconfigure tzdata #(selezionare continente e città)

  > apt install -y nginx

  > rm /etc/nginx/sites-enabled/default

  > apt install -y certbot python-certbot-nginx

  > reboot

  > certbot certonly --nginx #(avrete le vostre chiavi fullchain e privkey per accedere in https)

  > systemctl status nginx #(se segna active in verde proseguite, altrimenti avete sbagliato)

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