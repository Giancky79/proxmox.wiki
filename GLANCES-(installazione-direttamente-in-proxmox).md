Direttamente nell'host

>     wget -O- https://bit.ly/glances | /bin/bash


>     nano /etc/systemd/system/glances.service

***

[Unit]
- Description = Glances in Web Server Mode
- After=network.target

[Service]
- ExecStart=/usr/local/bin/glances -w
- Restart=on-abort
- RemainAfterExit=yes

[Install]
- WantedBy=multi-user.target

***


>     systemctl enable glances.service

>     systemctl start glances.service

>     systemctl status glances.service



GLANCES PYTHON

>     apt install python3-pip

>     pip install glances

>     pip install bottle

>     glances -w

se si avvia correttamente renderlo automatico 

>      nano /etc/systemd/system/glances.service

***

[Unit]
- Description = Glances in Web Server Mode
- After=network.target

[Service]
- ExecStart=/usr/local/bin/glances -w
- Restart=on-abort
- RemainAfterExit=yes

[Install]
- WantedBy=multi-user.target

***


>     systemctl enable glances.service

>     systemctl start glances.service

>     systemctl status glances.service