Info lxc:

*       Debian 10
*       Non privilegiato

Features da attivare:

*       Nessuna

Comandi installazione:

*      apt update -y && apt upgrade -y && reboot
*      apt install curl -y
*      curl -s -S -L https://raw.githubusercontent.com/AdguardTeam/AdGuardHome/master/scripts/install.sh | sh -s -- -v




/opt/AdGuardHome/AdGuardHome -s start|stop|restart|status|install|uninstall