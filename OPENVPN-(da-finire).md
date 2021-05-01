Info lxc:

*      Debian 10 
*      Non privilegiato 

***

Features da attivare:

*      Nessuno

***

Da shell proxmox aggiungere la seguente configurazione:

*      nano /etc/pve/lxc/<id-lxc>.conf

***

    lxc.cgroup.devices.allow: c 10:200 rwm
    lxc.mount.entry: /dev/net dev/net none bind,create=dir

***

Comandi per installazione:

1.      apt update - y && apt upgrade -y && reboot

1.      apt install openvpn -y

1.      wget https://git.io/vpn -O openvpn-install.sh && bash openvpn-install.sh

***

configurazione

***
pct pull <id lxc> percorso percorso

scp root@ip-proxmox:/percorso/file /percorso/file 

cd /etc/openvpn/server/easy-rsa

cd /root

#chown 100000:100000 /dev/net/tun

verificare permessi se cambiati:

#ls -l /dev/net/tun
