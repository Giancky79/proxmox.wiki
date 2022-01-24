Info lxc:

*     Debian 11
*     Non privilegiato

Features da attivare:

*     keyctl
*     nesting

Configurare chiavetta cc25xx/26xx senza supporto usb dentro lxc:

da shell proxmox:

*     lsusb

esempio di risposta: `Bus 001 Device 002: ID 0451:16c8 Texas Instruments, Inc.` 

*     nano /etc/udev/rules.d/80.rules

Inserire nel file:

*      SUBSYSTEMS=="usb", ATTRS{idVendor}=="0451", ATTRS{idProduct}=="16c8", MODE="0777", SYMLINK+="z2m"

*     ctrl+x
*     shift+y
*     invio

*     udevadm control --reload-rules && udevadm trigger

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

*     nano /etc/udev/rules.d/99-usb-serial.rules

Inserire nel file:

*     SUBSYSTEMS=="usb", KERNEL=="ttyUSB*", ATTRS{idVendor}=="1a86", ATTRS{idProduct}=="7523", SYMLINK+="z2m", MODE="0777", GROUP="dialout" 

*     ctrl+x
*     shift+y
*     invio

*     udevadm control --reload-rules && udevadm trigger

*     nano /etc/pve/lxc/<id-lxc>.conf

Copiare le seguenti righe in fondo al file:

*     lxc.cgroup.devices.allow: c 189:* rwm
*     lxc.mount.entry: /dev/z2m dev/ttyUSB0 none bind,optional,create=file

Verificare il corretto riconoscimento via shell proxmox:

*     ls -lah /dev/z2m

***

installazione di zigbee2mqtt:

*     apt install git

git clone https://github.com/Koenkk/zigbee2mqtt.git /opt/zigbee2mqtt

chown -R root:root /opt/zigbee2mqtt

cd /opt/zigbee2mqtt

apt install -y python3-venv

python3 -m venv .

source /opt/zigbee2mqtt/bin/activate

pip install --upgrade pip wheel setuptools

pip install nodeenv

nodeenv -p -n 10.15.1

deactivate

source /opt/zigbee2mqtt/bin/activate

cd /opt/zigbee2mqtt

npm ci

deactivate

source /opt/zigbee2mqtt/bin/activate

npm start

ctrl + c

deactivate

***

[Unit]
Description=zigbee2mqtt
After=network.target

[Service]
ExecStart=/bin/bash -c 'source /opt/zigbee2mqtt/bin/activate; /opt/zigbee2mqtt/bin/npm start'
WorkingDirectory=/opt/zigbee2mqtt
StandardOutput=inherit
StandardError=inherit
Restart=always
User=root

[Install]
WantedBy=multi-user.target

 systemctl enable servicename.service.

--------------




nano /etc/systemd/system/zigbee2mqtt.service

[Unit]
Description=zigbee2mqtt
After=network.target

[Service]
ExecStart=/bin/bash -c 'source /opt/zigbee2mqtt/bin/activate; /opt/zigbee2mqtt/bin/npm start'
WorkingDirectory=/opt/zigbee2mqtt
StandardOutput=inherit
StandardError=inherit
Restart=always
User=root

[Install]
WantedBy=multi-user.target

systemctl start zigbee2mqtt

systemctl status zigbee2mqtt.service

systemctl enable zigbee2mqtt.service

***

#  AGGIORNAMENTO

*      systemctl stop zigbee2mqtt
*      cd /opt/zigbee2mqtt
*      source /opt/zigbee2mqtt/bin/activate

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



journalctl -u zigbee2mqtt.service -f