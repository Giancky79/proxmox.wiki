Da non confondere con Hassio

`docker run -d --name hass --restart always -v /root/docker/hass:/config -p 8123:8123 homeassistant/home-assistant`

Per accedere alla cartella di Home Assistant useremo samba per transferire i quantità di file, per i singoli file useremo 

[home_assist]
  comment = config
  path = /root/docker/homeassistant
  valid users = root
  force group = root
  create mask = 0660
  directory mask = 0771
  writable = yes
