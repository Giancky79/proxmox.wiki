*** Creare CT (preferito debian)
  
  > aprire porte 80 e 443 verso vostro server

  > una volta creato e configurato, avviare, da console interna accedere con root e password configurata

  > apt-get update

  > apt-get upgrade

  > dpkg-reconfigure tzdata (selezionare continente e città)

  > apt-get install nginx

  > reboot

  > systemctl status nginx

  > apt-get install curl

  > curl http://ip interno (se ok, compariranno info)

  > nano /etc/nginx/sites-available/www.nome-dominio.conf 

***

Copiare in /etc/nginx/sites-available/www.dominio-scelto.conf il seguente file

[esempio](https://github.com/Giancky79/proxmox/blob/master/proxmox.conf)

***

  > salvate (ctrl + x), 

