apt update -y && apt upgrade -y && reboot

apt install mosquitto

mosquitto_passwd -c passwords <nome utente>