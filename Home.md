On proxmox
qm set <vmid> -serial /dev/tty_remote_serial

 next

example config tcp to serial tty 

pty,link=/dev/tty_remote_serial,waitslave tcp:10.8.50.6:1195