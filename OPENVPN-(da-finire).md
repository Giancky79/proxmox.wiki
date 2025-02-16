Info lxc:

*      Debian 12
*      Non privilegiato 

***

Features da attivare:

*      Nessuno

***

Da shell proxmox aggiungere la seguente configurazione:

*      nano /etc/pve/lxc/<id-lxc>.conf

***

     lxc.cgroup2.devices.allow: c 10:200 rwm
     lxc.mount.entry: /dev/net dev/net none bind,create=dir

***

Comandi per installazione:

1.      apt update; apt upgrade -y; reboot

1.      wget https://git.io/vpn -O openvpn-install.sh && bash openvpn-install.sh

***

configurazione
da completare
***
pct pull <id lxc> percorso percorso

scp root@ip-proxmox:/percorso/file /percorso/file 

nano /etc/ssh/sshd_config

PermitRootLogin yes

systemctl restart ssh

nano /etc/openvpn/server/server.conf



push "dhcp-option DNS 10.8.0.1"

systemctl restart openvpn-server@server