Info:

*     Debian 10
*     Non privilegiato
*     Venv
Features:

kfjf
fjf


Passaggio fondamentale per riconoscere la chiavetta cc25xx dentro il contenitore

> inserire 

> inserire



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

aggiornare

systemctl stop zigbee2mqtt
cd /opt/zigbee2mqtt

# Activate environment
source /opt/zigbee2mqtt/bin/activate

# Backup configuration
cp -R data data-backup

# Update
git checkout HEAD -- npm-shrinkwrap.json
git pull
npm ci

# Restore configuration
cp -R data-backup/* data
rm -rf data-backup

# Deactivate environment
deactivate

# Start Zigbee2MQTT
systemctl start zigbee2mqtt

 systemctl enable servicename.service.

ZIGBEE2MQTT

lsusb

Bus 001 Device 002: ID 0451:16c8 Texas Instruments, Inc. 

nano /etc/udev/rules.d/80.rules

SUBSYSTEMS=="usb", ATTRS{idVendor}=="0451", ATTRS{idProduct}=="16c8", MODE="0777", SYMLINK+="z2m"

udevadm trigger

ls -lah /dev/z2m

lsusb |grep -i texas

 ls -l /dev/bus/usb/001/002

nano /etc/pve/lxc/<id-lxc>.conf

lxc.cgroup.devices.allow: c 189:* rwm
lxc.mount.entry: /dev/z2m dev/ttyACM0 none bind,optional,create=file

apt install git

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

# Restore configuration

1.      cp -R data-backup/* data
1.      rm -rf data-backup
1.      systemctl start zigbee2mqtt


***
Touchlink

*      rm -rf node_modules && npm install



journalctl -u zigbee2mqtt.service -f