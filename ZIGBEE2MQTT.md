LXC con Debian 10

Passaggio fondamentale per riconoscere la chiavetta cc25xx dentro il contenitore

> inserire 

> inserire

creazione del contenitore lxc non privilegiato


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
