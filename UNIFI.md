 Contenitore LXC con Template Debian 9

  > apt-get install dirmngr -y

  > apt update && apt install ca-certificates apt-transport-https -y

  > echo 'deb http://www.ui.com/downloads/unifi/debian stable ubiquiti' | tee /etc/apt/sources.list.d/100-ubnt-unifi.list

  > wget -O /etc/apt/trusted.gpg.d/unifi-repo.gpg https://dl.ui.com/unifi/unifi-repo.gpg

  > apt-key adv --keyserver keyserver.ubuntu.com --recv 06E85760C0A52C50 

  > apt update

  > apt install unifi -y
 
### ora potete accedere con https://ip-ct:8443