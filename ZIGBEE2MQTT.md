Info lxc:

*     Debian 11
*     Non privilegiato
*     1 gb ram

Features da attivare:

*     keyctl
*     nesting

Configurare chiavetta cc25xx/26xx senza supporto usb dentro lxc:

da shell proxmox:

*     lsusb

esempio di risposta: `Bus 001 Device 002: ID 0451:16c8 Texas Instruments, Inc.` 

*     nano /etc/udev/rules.d/99-zigbee-serial.rules

Inserire nel file:

*      SUBSYSTEMS=="usb", ATTRS{idVendor}=="0451", ATTRS{idProduct}=="16c8", MODE="0744", SYMLINK+="z2m"

*     ctrl+x
*     shift+y
*     invio

*     udevadm control --reload-rules

*     nano /etc/pve/lxc/<id-lxc>.conf

Copiare le seguenti righe in fondo al file:

*     lxc.cgroup.devices.allow: c 189:* rwm
*     lxc.mount.entry: /dev/z2m dev/ttyACM0 none bind,optional,create=file

Verificare il corretto riconoscimento via shell proxmox:

*     ls -lah /dev/z2m

***

Configurare chiavetta cc25xx/26xx con supporto usb dentro lxc:

da shell proxmox:

*     lsusb

esempio di risposta: `Bus 001 Device 003: ID 1a86:7523 QinHeng Electronics CH340 serial converter`

*     nano /etc/udev/rules.d/99-zigbee-serial.rules

Inserire nel file:

*     SUBSYSTEMS=="usb", KERNEL=="ttyUSB*", ATTRS{idVendor}=="1a86", ATTRS{idProduct}=="7523", SYMLINK+="z2m", MODE="0744", GROUP="dialout" 
      


~~SUBSYSTEM=="tty"~~
    


*     ctrl+x
*     shift+y
*     invio

*     udevadm control --reload-rules

~~udevadm control --reload-rules && udevadm trigger~~

*     nano /etc/pve/lxc/<id-lxc>.conf

Copiare le seguenti righe in fondo al file:

*     lxc.cgroup.devices.allow: c 189:* rwm
*     lxc.mount.entry: /dev/z2m dev/ttyUSB0 none bind,optional,create=file

Verificare il corretto riconoscimento via shell proxmox:

*     ls -lah /dev/z2m

***

installazione di zigbee2mqtt:

*     apt install -y curl

*     curl -fsSL https://deb.nodesource.com/setup_16.x | bash -

*     apt install -y nodejs npm git make g++ gcc

*     git clone https://github.com/Koenkk/zigbee2mqtt.git /opt/zigbee2mqtt

*     cd /opt/zigbee2mqtt

*     npm ci

*     npm start

***

*     nano /etc/systemd/system/zigbee2mqtt.service

>     [Unit]
>     Description=zigbee2mqtt
>     After=network.target
>     [Service]
>     ExecStart=/usr/bin/npm start
>     WorkingDirectory=/opt/zigbee2mqtt
>     StandardOutput=inherit
>     # Or use StandardOutput=null if you don't want Zigbee2MQTT messages filling syslog, for more options see systemd.exec(5)
>     StandardError=inherit
>     Restart=always
>     User=root
>     [Install]
>     WantedBy=multi-user.target

***

*     systemctl start zigbee2mqtt

*     systemctl status zigbee2mqtt.service

*     systemctl enable zigbee2mqtt.service

***

#  AGGIORNAMENTO

*      systemctl stop zigbee2mqtt
*      cd /opt/zigbee2mqtt

# Backup configuration

*      cp -R data data-backup

# Update

*      git checkout HEAD -- npm-shrinkwrap.json
*      git pull
*      npm ci

## in caso di errore 

`error: Your local changes to the following files would be overwritten by merge:`
`package.json`

*      git checkout HEAD -- package.json

# Restore configuration

1.      cp -R data-backup/* data
1.      rm -rf data-backup
1.      systemctl start zigbee2mqtt


***
Touchlink

*      rm -rf node_modules && npm install


*      journalctl -u zigbee2mqtt.service -f