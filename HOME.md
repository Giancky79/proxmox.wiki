"Benvenuti nella mia wiki, con Proxmox, cercando le varie info frammentate trovate in rete, sopratutto alle "X" procedure di eseguire i vari comandi che non sempre corrispondevano causa versione precedente o non erano comprensibili per me. Sicuramente accadrà lo stesso a chi arriverà in questo github sperduto, ma se siete arrivati qui, vuol dire che anche voi cercate una luce in fondo a questo oscuro cammino.
Troverete alcuni passaggi per avere Proxmox funzionante, sicuramente ci saranno delle lacune, ma tranquilli, il mio sapere sarà il vostro e ogni volta aggiornerò le varie istruzioni.

Troverete "Home Assistant" con i vari contenitori da usare in docker all'interno di un contenitore lxc, vi chiederete a questo punto, - perchè usare un contenitore nel contenitore? - bella domanda, partiamo col principio che lxc e docker, sono 2 contenitori che possono eseguire all'interno dei programmi. Lxc sfrutterà le risorse dell'host come se fosse diretto nella macchina ma limitato in alcune funzioni, creando una specie di sandbox dove tutto si può fare ma nulla va a toccare le parti delicate del sistema operativo, quindi no rischi di codice malevolo nell'host. Docker ha lo stesso principio a differenza che ogni contenitore creato ha una porzione di os pre-caricato internamente per avviare l'unico programma per cui nasce." In ogni caso per i meno esperti vi consiglio una vm con Debian senza de (desktop) e ssh come servizio attivo, per l'installazione di Hassio vi rimando a questo:
  > [Base Debian](https://www.techrepublic.com/article/how-to-install-a-minimal-debian-server/) 
  La base per la VM sul quale installare Hassio

  > [Hassio](https://www.home-assistant.io/hassio/installation/#alternative-install-on-a-generic-linux-host)

Qui la lista dei vari docker che andremo ad installare:

* [Docker](https://github.com/Giancky79/proxmox/wiki/DOCKER-(lxc)-(con-base-debian-10))
* [Home Assistant](https://github.com/Giancky79/proxmox/wiki/HOME-ASSISTANT-(non-hass.io)-(docker))
* [Node-Red](https://github.com/Giancky79/proxmox/wiki/NODE-RED-(docker))
* [HA Dockermon](https://github.com/Giancky79/proxmox/wiki/HA-DOCKERMON-(docker)-beta)
* [Portainer](https://github.com/Giancky79/proxmox/wiki/PORTAINER-(docker))  