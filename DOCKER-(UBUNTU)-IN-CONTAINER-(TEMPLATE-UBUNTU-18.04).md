## Sarà la base per tutti i docker (base ubuntu), clonandolo

### Bisogna flaggare in Features (tenere attivo unprivileged, altrimenti non saranno attivi):

  > keyctl

  > Nesting

### Avviate

  > apt update -y && apt upgrade -y && reboot

  > apt install apt-transport-https ca-certificates curl software-properties-common

  > curl -fsSL https://download.docker.com/linux/ubuntu/gpg | apt-key add -

  > add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"

  > apt update

  > apt install docker-ce -y

  > systemctl status docker 

### se è verde proseguite, se rosso avete sbagliato qualcosa



docker run -d \
--name="hass" \
--restart on-failure \
-v /home/hass_config:/config \
-e "TZ=Europe/Rome" \
-p 8123:8123 \
homeassistant/intel-nuc-homeassistant



homeassistant/amd64-hassio-supervisor
