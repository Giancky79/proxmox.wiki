## Disable Commercial Repo
  > sed -i "s/^deb/\#deb/" /etc/apt/sources.list.d/pve-enterprise.list

## Add PVE Community Repo 5.X
  > echo "deb http://download.proxmox.com/debian/pve stretch pve-no-subscription" > /etc/apt/sources.list.d/pve-no-enterprise.list

## Add PVE Community Repo 6.X
  > echo "deb http://download.proxmox.com/debian/pve buster pve-no-subscription" > /etc/apt/sources.list.d/pve-no-enterprise.list

## Remove startup message
  > sed -i.bak "s/data.status !== 'Active'/false/g" /usr/share/javascript/proxmox-widget-toolkit/proxmoxlib.js && systemctl restart pveproxy.service

  > sed -i.bak 's/NotFound/Active/g' "/usr/share/perl5/PVE/API2/Subscription.pm" && systemctl restart pveproxy.service

# Aggiungere e formattare disco con proxmox

## Partenza con un hdd formattato ext4

Da Proxmox, sotto disks, selezionate l'hdd ed in fine selezionate 'Initialize Disk with GPT'

selezionare la tipologia da creare (LVM, LVM-Thin, Directory, ZFS)

## Partenza con un hdd da formattare

Da proxmox, sotto disk cercare l'hdd da formattare

Da terminale, digitare:

cfdisk /dev/sdx   (inserire la lettera corrispondente al posto della x)

selezionare tutte le sotto partizioni se ci sono ed eliminatele andando sulla voce < delete > uno per uno

confermate con < write > ed in fine < quit >

## Aggiungere hdd senza formattarlo
   
  > nano /etc/pve/storage.cfg

  > dir: dati
        path /mnt/pve/dati
        content iso,snippets,images,rootdir,vztmpl,backup
        is_mountpoint 1
        nodes pve


# Bonus
## Cambiare password CT (lxc)
  
### avviare ct e da shell proxmox
  
  > pct enter (numero container)

  > passwd root

### mettere psw nuova
