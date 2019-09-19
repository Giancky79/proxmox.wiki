Da non confondere con Hassio

`docker run -d \`
`--name hass \`
`--restart always \`
`-v /root/docker/hass:/config \`
`-e “TZ=Continente/Capitale” \`
`-p 8123:8123 \`
`homeassistant/home-assistant`

