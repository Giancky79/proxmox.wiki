ls -l /dev/disk/by-uuid

/etc/systemd/system/mnt-pve-backup.mount
non dovrebbe servire /etc/systemd/system/multi-user.target.wants/mnt-pve-backup.mount

copiare contenuto entrambi i percorsi:

***

 [Install]
 WantedBy=multi-user.target

 [Mount]
 Options=defaults
 Type=ext4
 What=/dev/disk/by-uuid/13178cc2-6062-4854-a8c2-78f316a8cc19
 Where=/mnt/pve/backup

 [Unit] 
 Description=Mount storage 'backup' under /mnt/pve

***

nano /etc/pve/storage.cfg

dir: backup 
        path /mnt/pve/backup
        content iso,snippets,images,rootdir,vztmpl,backup 
        is_mountpoint 1
        nodes pve

systemctl status mnt-pve-backup.mount 

systemctl enable mnt-pve-backup.mount 

systemctl start mnt-pve-backup.mount 


Dischi vm/lxc proxmox

cd /dev/pve

pvesm free local-lvm:vm-xxx-disk-x