
Instructions
============

#### IP Address

    192.168.1.222

#### Supports SSH and FTP

User: `pi`

Pass: `cookie123`

#### Configuration Files

- /home/pi/rpi-consumer/docker-compose.yml

This is where you’ll change the mount points.  It’s currently configured to be mounted to a hard drive that’s mounted on /medi/blackbox/, so change that to whatever mount point you have configured

- /home/pi/rpi-consumer/.env

This is the “private” settings file that isn’t included in the actual github repository because it contains passwords and such.  You shouldn’t have to change this.  It includes a special URL that automatically updates your publicly accessible domain.

#### Commands

After you’ve changed any configuration files, you’ll need to restart the services to see the changes.


    cd /home/pi/rpi-consumer
    docker-compose restart    


Goals
=========
- setup a reverse ssh tunnel (autossh) for maintenance access behind firewalls
- automatically restart vpn service on crash (potentially already works)
- use technologies:
  - openvpn
  - transmission
  - sonarr
  - radarr
- auto updating dynamic dns provider (afraid dns)
- increase performance by not using vpn encryption
- autostart all services on boot

