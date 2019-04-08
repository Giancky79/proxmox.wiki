*** Creare CT (preferito debian)
una volta creato e configurato, avviare, da console interna accedere con root e password configurata

  > apt-get update

  > apt-get upgrade

  > apt-get install nginx

  > reboot

  > systemctl stop nginx

  > apt-get install curl

  > curl http://ip interno ()

  > nano /etc/nginx/sites-available/www.nome-dominio.conf

***

Copiare in /etc/nginx/sites-available/www.dominio-scelto.conf il seguente file

[esempio](https://github.com/Giancky79/proxmox/blob/master/proxmox.conf)

***
