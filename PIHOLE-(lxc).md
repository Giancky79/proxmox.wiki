Info:

*      debian 10 
*      non privilegiato 

***

Features da attivare:

*      nessuno

***

Comandi da lanciare:

1.     apt update -y && apt upgrade -y && reboot
1.     apt install -y curl
1.     curl -sSL https://install.pi-hole.net | bash


## Questa stringa per cambiare password d'accesso

  > pihole -a -p

## La lista per bloccare

  > https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts

  > https://mirror1.malwaredomains.com/files/justdomains

  > https://urlhaus.abuse.ch/downloads/hostfile/

  > https://infosec.cert-pa.it/analyze/listdomains.txt

  > https://infosharing.cybersaiyan.it/feeds/CS-PIHOLE
  
  > https://mirror1.malwaredomains.com/files/justdomains

  > https://raw.githubusercontent.com/anudeepND/blacklist/master/adservers.txt

  > https://v.firebog.net/hosts/AdguardDNS.txt

  > https://filtri-dns.ga/filtri.txt

  > https://phishing.army/download/phishing_army_blocklist_extended.txt

  > https://raw.githubusercontent.com/hoshsadiq/adblock-nocoin-list/master/hosts.txt

  Si ringrazia Andrea Draghetti, fonte di ispirazione per PiHole
  (Fonte https://www.andreadraghetti.it/block-list-e-white-list-per-pi-hole-e-ad-blocker/)


## Per aggiornare PiHole

  > pihole -up

## Configurazione per Home Assistant o Hassio

  > [Pi Hole](https://github.com/Giancky79/Hassio/tree/master/packages/pihole)