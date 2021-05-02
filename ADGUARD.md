apt update -y && apt upgrade -y && reboot
apt install curl -y
curl -sSL https://raw.githubusercontent.com/AdguardTeam/AdGuardHome/master/scripts/install.sh | sh