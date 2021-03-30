

[Vscode](https://github.com/cdr/code-server)

apt update -y && apt upgrade -y && reboot

apt install curl 

curl -fsSL https://code-server.dev/install.sh | sh

nano ~/.config/code-server/config.yaml



>     bind-addr: 10.0.1.45:8080  
>     auth: password
>     password: ****
>     cert: false


 
