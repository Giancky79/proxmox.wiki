##  [Docker-(lxc)](https://github.com/Giancky79/proxmox/wiki/DOCKER-(lxc)) e [bitwarden-rs](https://github.com/dani-garcia/bitwarden_rs)

  > apt update -y && apt upgrade -y && reboot

  > docker run -d --name bitwarden --restart always -v /bw-data/:/data/ -p xx:80 bitwardenrs/server:latest

  > #al posto di xx mettere porta a scelta 