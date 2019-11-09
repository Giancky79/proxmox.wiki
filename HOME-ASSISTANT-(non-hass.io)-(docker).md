Da non confondere con Hassio

  > docker run --init -d --name hass --restart always -v /root/docker/hass:/config -e TZ=Europe/Rome --net host --device /dev/ttyUSB0 homeassistant/home-assistant:stable


Per accedere alla cartella di Home Assistant useremo samba per trasferire grandi quantità di file [samba_hass](https://github.com/Giancky79/proxmox/blob/master/samba_hass.conf), per i singoli file useremo [hass-config](https://github.com/Giancky79/proxmox/wiki/HASS-CONFIG-(docker))

n.b. - non usare, ancora da provare  --privileged --device /dev/ttyUSB1 --device /dev/ttyACM0