## Sarà la base per tutti i docker (base ubuntu), clonandolo

### Bisogna flaggare in Features:

  > keyctl

  > Nesting

### Avviate

  > apt update -y && apt upgrade -y && reboot
 
  > apt install apt-transport-https ca-certificates curl gnupg2 software-properties-common

  > curl -fsSL https://download.docker.com/linux/debian/gpg | sudo apt-key add -

  > add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/debian $(lsb_release -cs) stable"

  > apt update

  > apt install docker-ce

  > systemctl status docker

