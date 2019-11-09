## Sarà la base per tutti i docker (base debian), clonandolo

### Bisogna flaggare in Features (tenere attivo unprivileged, altrimenti non saranno attivi):

  > keyctl

  > Nesting

### Avviate

  > apt update -y && apt upgrade -y && reboot

  > dpkg-reconfigure tzdata
 
  > apt install apt-transport-https ca-certificates curl gnupg2 software-properties-common

  > curl -fsSL https://download.docker.com/linux/debian/gpg | apt-key add -

  > add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/debian $(lsb_release -cs) stable"

  > apt update

  > apt install -y docker-ce

  > systemctl status docker

### se è verde proseguite, se rosso avete sbagliato qualcosa

### N.B. attualmente con proxmox per avviare docker in lxc bisogna mettere in 

  > nano /etc/pve/nodes/pve/lxc/xxx.conf #(xxx è il numero di contenitore)

  > `lxc.apparmor.raw: mount,`

### Per condividere le USB all'interno dei vari docker andremo ad aggiungere queste righe dentro il file di configurazione di Proxmox attraverso la shell (non la console del contenitore)

  > lanciare lsusb nella shell di proxmox, segnare il gruppo della usb interessato, nel mio caso è 189

  > nano /etc/pve/nodes/pve/lxc/xxx.conf #(xxx è il numero di contenitore) 

  > `lxc.cgroup.devices.allow: c 189:* rw`

  > `lxc.mount.entry: /dev/ttyUSB0 dev/ttyUSB0 none bind,optional,create=file`

  > `lxc.mount.entry: /dev/ttyUSB1 dev/ttyUSB1 none bind,optional,create=file`

  > `lxc.mount.entry: /dev/ttyACM0 dev/ttyACM0 none bind,optional,create=file`


#lxc.apparmor.profile: unconfined