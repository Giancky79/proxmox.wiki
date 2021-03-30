Info:

*      Debian 10 
*      Non privilegiato 

***

Features da attivare:

*      Nessuno

***

Comandi da lanciare:

1.     apt update -y && apt upgrade -y && reboot
1.     apt install -y curl
1.     curl -sSL https://install.pi-hole.net | bash

***

Una volta configurato pihole potete resettare password per accedere da http://ip/admin da terminale:

*      pihole -a -p

***

Per aggiornare pihole da terminale:

*      pihole -up

***

Liste per pihole:

1.     https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts
1.     https://mirror1.malwaredomains.com/files/justdomains
1.     https://urlhaus.abuse.ch/downloads/hostfile/
1.     https://infosec.cert-pa.it/analyze/listdomains.txt
1.     https://infosharing.cybersaiyan.it/feeds/CS-PIHOLE
1.     https://mirror1.malwaredomains.com/files/justdomains
1.     https://raw.githubusercontent.com/anudeepND/blacklist/master/adservers.txt
1.     https://v.firebog.net/hosts/AdguardDNS.txt
1.     https://filtri-dns.ga/filtri.txt
1.     https://phishing.army/download/phishing_army_blocklist_extended.txt
1.     https://raw.githubusercontent.com/hoshsadiq/adblock-nocoin-list/master/hosts.txt

***

Si ringrazia Andrea Draghetti, fonte di ispirazione per PiHole (Fonte https://www.andreadraghetti.it/block-list-e-white-list-per-pi-hole-e-ad-blocker/)

***

Configurazione tipo per Home Assistant:

[Pi Hole](https://github.com/Giancky79/Hassio/tree/master/packages/pihole)