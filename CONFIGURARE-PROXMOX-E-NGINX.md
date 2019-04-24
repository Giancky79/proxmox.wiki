*** Creare CT (ubuntu)
  
  > aprire porte 80 e 443 verso vostro server

  > una volta creato e configurato, avviare, da console interna accedere con root e password configurata

  > apt-get update

  > apt-get upgrade

  > dpkg-reconfigure tzdata (selezionare continente e città)

  > echo "deb http://deb.debian.org/debian stretch-backports main" | tee -a /etc/apt/sources.list

  > apt-get update

  > apt-get install nginx

  > apt-get install certbot python-certbot-nginx -t stretch-backports -y

  > reboot

  > certbot --nginx certonly (avrete le vostre chiavi fullchain e privkey per accedere in https)

  > systemctl status nginx (se segna active in verde proseguite, altrimenti avete sbagliato)

  > apt-get install curl

  > curl http://ip interno (se ok, compariranno info)

  > nano /etc/nginx/sites-available/www.nome-dominio.conf 

***

Copiare in /etc/nginx/sites-available/www.dominio-scelto.conf il seguente file

[esempio](https://github.com/Giancky79/proxmox/blob/master/proxmox.conf)

***

  > salvate (ctrl + x)
  
  > ln -s /etc/nginx/sites-available/www.dominio-scelto.conf /etc/nginx/sites-enabled/www.dominio-scelto.conf 
  
  > nginx -t (syntax ok, proseguite, altrimenti controllate dove c'è errore)

  > systemctl reload nginx

  > provate a collegarvi con dominio-scelto

  > benvenuti in proxmox
