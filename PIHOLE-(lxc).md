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

ADS and Privacy
1.     https://adaway.org/hosts.txt
1.     https://v.firebog.net/hosts/AdguardDNS.txt
1.     https://filtri-dns.ga/filtri.txt

ADS and Privacy more aggressive (they can block regular traffic)
1.     https://v.firebog.net/hosts/Easylist.txt
1.     https://raw.githubusercontent.com/anudeepND/blacklist/master/adservers.txt

Malware
1.     https://urlhaus.abuse.ch/downloads/rpz/ or https://urlhaus.abuse.ch/downloads/hostfile/
1.     https://infosec.cert-pa.it/analyze/listdomains.txt
1.     https://infosharing.cybersaiyan.it/feeds/CS-PIHOLE

Phishing
1.     https://phishing.army/download/phishing_army_blocklist_extended.txt

Cryptojacking
1.     https://zerodot1.gitlab.io/CoinBlockerLists/hosts_browser

***

Si ringrazia Andrea Draghetti, fonte di ispirazione per PiHole (Fonte https://www.andreadraghetti.it/block-list-e-white-list-per-pi-hole-e-ad-blocker/)

***

Configurazione tipo per Home Assistant:

[Pi Hole](https://github.com/Giancky79/Hassio/tree/master/packages/pihole)