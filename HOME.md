"Benvenuti nella mia wiki, ero partito con Proxmox, cercando di girare intorno alle info frammentate trovate in rete, sopratutto a gli "X" modi di eseguire i vari comandi che non sempre corrispondevano o non erano comprensibili per me. Sicuramente accadrà lo stesso a chi arriverà in questo github sperduto, ma se siete arrivati qui, vuol dire che anche voi cercate una luce in fondo a questo oscuro cammino.
Troverete alcuni passaggi per avere Proxmox funzionante, sicuramente ci saranno delle lacune, ma tranquilli, il mio sapere sarà il vostro.

Troverete "Home Assistant" con i vari contenitori da usare in docker all'interno di un contenitore lxc, vi chiederete a questo punto, - perchè usare un contenitore nel contenitore? - bella domanda, partiamo col principio che lxc e docker, sono 2 contenitori che possono eseguire all'interno dei programmi. Lxc sfrutterà le risorse dell'host come se fosse diretto nella macchina ma limitato in alcune funzioni, creando una specie di sandbox dove tutto si può fare ma nulla va a toccare le parti delicate del sistema operativo, quindi no rischi di codice malevolo nell'host. Docker ha lo stesso principio a differenza che ogni contenitore creato  "

* [Home Assistant](https://github.com/Giancky79/proxmox/wiki/HOME-ASSISTANT-(non-hass.io)-(docker))
* [Node-Red](https://github.com/Giancky79/proxmox/wiki/NODE-RED-(docker))
* [HA Dockermon](https://github.com/Giancky79/proxmox/wiki/HA-DOCKERMON-(docker)-beta)
* [Portainer](https://github.com/Giancky79/proxmox/wiki/PORTAINER-(docker))  