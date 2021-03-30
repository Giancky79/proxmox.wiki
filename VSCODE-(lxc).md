[Vscode](https://github.com/cdr/code-server)

Info:

*      debian 10 
*      non privilegiato

***

Features da attivare:

*      nessuna features

***

Comandi da lanciare:

1.      apt update -y && apt upgrade -y && reboot
1.      apt install curl 
1.      curl -fsSL https://code-server.dev/install.sh | sh

***

Configurazione tipo:

*       nano ~/.config/code-server/config.yaml

>        bind-addr: ip:8080  
>        auth: password
>        password: #mettere password
>        cert: false

Per avviare automaticamente

*       systemctl enable --now code-server@$USER
