Info lxc:

*      Debian 12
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

Non serve ricordare la password fornita alla fine dell'installazione, da terminale:

*     sudo pihole -a -p

***

Per aggiornare da terminale:

*     sudo pihole -up

***

Liste per pihole:

ADS and Privacy
1.     https://raw.githubusercontent.com/AdAway/adaway.github.io/master/hosts.txt
1.     https://v.firebog.net/hosts/AdguardDNS.txt
1.     https://filtri-dns.ga/filtri.txtt

ADS and Privacy more aggressive (they can block regular traffic)
1.     https://v.firebog.net/hosts/Easylist.txt

Malware
1.     https://urlhaus.abuse.ch/downloads/rpz/ or https://urlhaus.abuse.ch/downloads/hostfile/


Phishing
1.     https://phishing.army/download/phishing_army_blocklist_extended.txt

Cryptojacking
1.     https://zerodot1.gitlab.io/CoinBlockerLists/hosts_browser

***

Si ringrazia Andrea Draghetti, fonte di ispirazione per PiHole (Fonte https://www.andreadraghetti.it/block-list-e-white-list-per-pi-hole-e-ad-blocker/)

***

Configurazione tipo per Home Assistant:

[Pi Hole](https://github.com/Giancky79/Hassio/tree/master/packages/pihole)