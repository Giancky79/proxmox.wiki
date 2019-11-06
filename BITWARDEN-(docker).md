## Contenitore lxc con docker (debian 10) 

  > apt update -y && apt upgrade -y && reboot

  > docker run -d --name bitwarden -v /bw-data/:/data/ -p xx:80 bitwardenrs/server:latest

  > # al posto di xx mettere porta a scelta 