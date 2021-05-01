info: 

*      debian 10

*      lxc

features:



comandi da lanciare per installazione:

apt update -y && apt upgrade -y && reboot

apt install mosquitto

mosquitto_passwd -c passwords <nome utente>