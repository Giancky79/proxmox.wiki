 Contenitore LXC con Template Debian 9

  > apt update && apt install ca-certificates apt-transport-https -y

  > echo 'deb http://www.ui.com/downloads/unifi/debian stable ubiquiti' | tee /etc/apt/sources.list.d/100-ubnt-unifi.list

  > wget -O /etc/apt/trusted.gpg.d/unifi-repo.gpg https://dl.ui.com/unifi/unifi-repo.gpg

  > apt update

  > apt install unifi -y
 
  > wget -qO - https://www.mongodb.org/static/pgp/server-4.2.asc | apt-key add -

  > echo "deb http://repo.mongodb.org/apt/debian stretch/mongodb-org/4.2 main" | tee /etc/apt/sources.list.d/mongodb-org-4.2.list
  
  > apt update
  
  > apt install mongodb-org -y

### ora potete accedere con https://ip-ct:8443