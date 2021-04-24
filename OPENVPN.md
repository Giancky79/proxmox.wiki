Info:

*      Debian 10 
*      Non privilegiato 

***

Features da attivare:

*      Nessuno

***

Configurazione da aggiungere in fondo ad lxc da shell:

*      nano /etc/pve/lxc/<id-lxc>.conf

***

    lxc.cgroup.devices.allow: c 10:200 rwm
    lxc.mount.entry: /dev/net dev/net none bind,create=dir

***

*      chown 100000:100000 /dev/net/tun

verificare permessi se cambiati:

*      ls -l /dev/net/tun


Comandi da lanciare:

apt update - y && apt upgrade -y && reboot

apt install openvpn git

git clone https://github.com/Nyr/openvpn-install

cd openvpn-install

bash openvpn-install.sh

configurazione