[Vscode](https://github.com/cdr/code-server)

Info contenitore:

1.      debian 10 
1.      non privilegiato
1.      nessuna features

***

Comandi da lanciare:

1.      apt update -y && apt upgrade -y && reboot
1.      apt install curl 
1.      curl -fsSL https://code-server.dev/install.sh | sh

***

Configurazione tipo:

1.      nano ~/.config/code-server/config.yaml

***

>       bind-addr: 10.0.1.45:8080  
>       auth: password
>       password: ****
>       cert: false


 
