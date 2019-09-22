## Home Assistant
da non confondere con Hassio

`docker run -d \`
`--name hass \`
`--restart always \`
`-v /root/docker/hass:/hass-config \`
`-v /etc/localtime:/etc/localtime:ro \`
`-p 8123:8123 \`
`homeassistant/home-assistant`

## Node-red

`docker run -d \`
`--name node-red \`
`--restart always \`
`-p 1880:1880 \`
`-u 0:0 \`
`-e TZ=Europe/Rome \`
`-v /root/docker/hass/node-red:/data \`
`nodered/node-red-docker:latest`