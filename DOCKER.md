Info lxc:

*     Debian 10

*     Non Privilegiato

***

Features da attivare:

*     Nesting

*     Keyctl

***

Comandi installazione:

modalità manuale:

1.     apt update -y && apt upgrade -y && reboot

1.     dpkg-reconfigure tzdata
 
1.     apt install -y apt-transport-https ca-certificates curl gnupg2 lsb-release
  
1.     curl -fsSL https://download.docker.com/linux/debian/gpg | gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

1.     echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/debian $(lsb_release -cs) stable" | tee /etc/apt/sources.list.d/docker.list > /dev/null 

1.     apt update

1.     apt install docker-ce docker-ce-cli containerd.io

modalità automatica:

1.     apt install -y apt-transport-https ca-certificates curl gnupg2 lsb-release

1.     curl -fsSL https://get.docker.com -o get-docker.sh

1.     sh get-docker.sh

***

Immagine di prova:

*      docker run hello-world

***


  > apt install docker-compose

docker-compose pull <nome container>

docker-compose up -d --build <nome container>

docker image prune -f

***

nano /etc/ssh/sshd_config

PermitRootLogin yes

systemctl restart ssh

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

