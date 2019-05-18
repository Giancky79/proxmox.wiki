# Disable Commercial Repo
  > sed -i "s/^deb/\#deb/" /etc/apt/sources.list.d/pve-enterprise.list

# Add PVE Community Repo
  > echo "deb http://download.proxmox.com/debian/pve stretch pve-no-subscription" > /etc/apt/sources.list.d/pve-no-enterprise.list

# Remove startup message
  > sed -i.bak "s/data.status !== 'Active'/false/g" /usr/share/javascript/proxmox-widget-toolkit/proxmoxlib.js && systemctl restart pveproxy.service

# Aggiungere e formattare disco con proxmox

### Partenza con un hdd vuoto (ad esempio sdb)

Da Proxmox, sotto disks, selezionate l'sdx da inserire, selezionate initialize disk 

*** Cambiare password CT
  > da terminale interno proxmox
  > pct enter (numero container)
  > passwd root
  > mettere psw nuova

