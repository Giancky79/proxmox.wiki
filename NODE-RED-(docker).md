## Node-red

`docker run -d`
`--name node-red`
`--restart always`
`-p 1880:1880`
`-u 0:0`
`-v /root/docker/node-red:/data`
`nodered/node-red-docker:latest`