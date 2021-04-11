NETWORK UPS TOOLS

***

Esempio Eaton

/etc/nut/nut.conf
MODE=netserver

***

/etc/nut/ups.conf
[eaton]
driver = usbhid-ups
port = auto
desc = "Eaton 5E"

***

/etc/nut/upsd.conf
LISTEN IP-PROXMOX PORT

***

/etc/nut/upsd.users,
[admin]
           password = mypass
           actions = SET
           instcmds = ALL

[slave]
         password = "test1234"
         upsmon slave

***

/etc/nut/upsmon.conf
MONITOR eaton@localhost 1 slave pass slave

SHUTDOWNCMD "/sbin/shutdown -h now"

***

/etc/init.d/nut-server restart
service nut-server restart

***

upscmd -l eaton  (lista eaton)


***

upsd -c reload

***

upscmd eaton beeper.disable
(password admin)

upscmd eaton beeper.status

***

Configurazione Addon HA

users:
  - username: ''
    password: ''
    instcmds:
      - all
    actions: []
devices:
  - name: eaton
    driver: dummy-ups
    port: /dev/null
    config: []

mode: netclient
shutdown_host: 'false'
remote_ups_host: ip proxmox
remote_ups_name: nome dispositivo
remote_ups_user: user
remote_ups_password: password