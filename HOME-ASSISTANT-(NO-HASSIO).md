Da non confondere con Hassio

docker run -d \
--name="hass" \
--restart on-failure \
-v /home/hass_config:/config \
-e "TZ=Europe/Rome" \
-p 8123:8123 \
homeassistant/homeassistant



homeassistant/amd64-hassio-supervisor
