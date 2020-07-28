> curl -L https://bit.ly/glances | /bin/bash


> nano /etc/systemd/system/glances.service



***


   `[Unit]`
   
   `Description=Glances`
   
   `After=network.target`


  `[Service]`

  `ExecStart=/usr/local/bin/glances -s`

  `Restart=on-abort `

  `RemainAfterExit=yes`


  `[Install]`

  `WantedBy=multi-user.target`


***


> systemctl enable glances.service

> systemctl start glances.service

