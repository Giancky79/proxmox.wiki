## Sarà la base per docker (lxc con base debian 10), clonatelo per avere la base già pronta

### Bisogna flaggare in Features (tenere attivo unprivileged, altrimenti non potrà essere attivato):

  > keyctl

  > nesting

### N.B. con proxmox 5.x (per la 6 non c'è bisogno), per avviare docker in lxc, bisogna aggiungere una stringa attraverso la shell di proxmox [fonte](https://forum.proxmox.com/threads/docker-in-lxc-problem-after-pve-kernel-update.56948):

  > nano /etc/pve/nodes/pve/lxc/xxx.conf #(xxx è il numero di contenitore)

  > `lxc.apparmor.raw: mount,`

### Per condividere le USB in lxc (se avviate senza non partiranno i container che usano le usb attivate), bisogna aggiungere queste stringhe, nel file di configurazione del lxc, attraverso la shell di proxmox (non la console del contenitore)

  > lanciare `ls -al /dev/bus/usb` nella shell di proxmox, segnare il gruppo dell'usb interessato, nel mio caso è 189

  > nano /etc/pve/nodes/pve/lxc/xxx.conf #(xxx è il numero di contenitore) 

  > `lxc.cgroup.devices.allow: c 189:* rwm`

  > `lxc.mount.entry: /dev/bus/usb dev/bus/usb none bind,optional,create=dir`

  > `lxc.mount.entry: /dev/ttyUSB0 dev/ttyUSB0 none bind,optional,create=file`

  > `lxc.mount.entry: /dev/ttyUSB1 dev/ttyUSB1 none bind,optional,create=file`

  > `lxc.mount.entry: /dev/ttyACM0 dev/ttyACM0 none bind,optional,create=file`


#lxc.apparmor.profile: unconfined

### Avviate e una volta dentro da console lanciate:

  > apt update -y && apt upgrade -y && reboot

  > dpkg-reconfigure tzdata
 
  > apt install -y apt-transport-https ca-certificates curl gnupg2 lsb-release
  
  > curl -fsSL https://download.docker.com/linux/debian/gpg | gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

  > curl -fsSL https://download.docker.com/linux/debian/gpg | apt-key add -

  > add-apt-repository "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/debian \
  
$(lsb_release -cs) stable" | tee /etc/apt/sources.list.d/docker.list > /dev/null 

 > apt update

  > apt install -y docker-ce

  > systemctl status docker

### se è verde proseguite, se rosso avete sbagliato qualcosa