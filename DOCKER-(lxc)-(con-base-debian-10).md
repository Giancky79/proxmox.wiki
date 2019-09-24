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

  > nano /etc/pve/lxc/xxx.conf #(xxx è il numero di contenitore)

  > `lxc.apparmor.raw: mount,`