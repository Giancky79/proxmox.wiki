Info:

*      Debian 10 
*      Non privilegiato 

***

Features da attivare:

*      Nessuno

***

Configurazione da aggiungere ad lxc:

*      nano /etc/pve/lxc/<id-lxc>.conf

***

`lxc.cgroup.devices.allow: c 10:200 rwm`
`lxc.mount.entry: /dev/net dev/net none bind,create=dir`

***
Comandi da lanciare:

