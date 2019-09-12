### Creare CT (Debian 9)
  
  > portforwarding porte 80 e 443 verso vostro CT Nginx
  
  > apt update && apt upgrade && reboot

  > dpkg-reconfigure tzdata (selezionare continente e città)

  > echo "deb http://deb.debian.org/debian stretch-backports main" | tee -a /etc/apt/sources.list

  > apt-get update

  > apt-get install nginx

  > apt-get install certbot python-certbot-nginx -t stretch-backports -y

  > reboot

  > certbot --nginx certonly (avrete le vostre chiavi fullchain e privkey per accedere in https)

  > systemctl status nginx (se segna active in verde proseguite, altrimenti avete sbagliato)

  > rm /etc/nginx/conf.d/default

  > rm /etc/nginx/sites-enabled/default

### Indicazioni per proxmox

  > nano /etc/nginx/conf.d/proxmox.conf

  > copiare codice [Proxmox](https://github.com/Giancky79/proxmox/blob/master/proxmox.conf) 

### Indicazioni per un indirizzo con più destinazioni
  
  > nano /etc/nginx/conf.d/diverse_destinazioni.conf

  > copiare codice [Un indirizzo per più destinazioni](https://github.com/Giancky79/proxmox/blob/master/multi_sites.conf)

  > nginx -t (se "ok", potete proseguire)

  > systemctl restart nginx

### Per il rinnovo automatico inserire questa stringa
 
  > certbot renew --dry-run

### provate a collegarvi con dominio-scelto, se correttamente configurato benvenuti in proxmox

Debian 10

  > apt install -y gnupg2 curl

    cat <<EOF >> /etc/apt/sources.list.d/nginx.list
    deb http://nginx.org/packages/debian/ buster nginx
    deb-src http://nginx.org/packages/debian/ buster nginx
    EOF

  > curl -L https://nginx.org/keys/nginx_signing.key | apt-key add -
