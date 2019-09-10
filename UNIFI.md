 Contenitore LXC con Template Ubuntu (19.04)

  > apt update && apt install ca-certificates apt-transport-https

  > echo 'deb http://www.ui.com/downloads/unifi/debian stable ubiquiti' | tee /etc/apt/sources.list.d/100-ubnt-unifi.list

  > wget -O /etc/apt/trusted.gpg.d/unifi-repo.gpg https://dl.ui.com/unifi/unifi-repo.gpg

  > apt update

  > apt install unifi
  
  > apt install mongodb

### ora potete accedere con https://ip-ct:8443