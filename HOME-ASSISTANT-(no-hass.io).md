Da non confondere con Hassio

docker run -d \
--name=hass \
--restart always \
-v /root/docker/home_assistant:/config \
-e “TZ=Europe/Rome” \
-p 8123:8123 \
homeassistant/home-assistant

