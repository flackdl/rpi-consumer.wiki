
Instructions
============

#### IP Address

    192.168.1.222

#### Supports SSH and FTP

User: `pi`

Pass: `cookie123`

#### Configuration Files

- `/home/pi/rpi-consumer/docker-compose.yml`

This is where you’ll change the mount points.  It’s currently configured to be mounted to a hard drive that’s mounted on `/medi/blackbox/`, so change that to whatever mount point you have configured

- `/home/pi/rpi-consumer/.env`

This is the “private” settings file that isn’t included in the actual github repository because it contains passwords and such.  You shouldn’t have to change this.  It includes a special URL that automatically updates your publicly accessible domain.

#### Commands

After you’ve changed any configuration files, you’ll need to restart the services to see the changes.


    cd /home/pi/rpi-consumer
    docker-compose restart    

#### URLS

- transmission: http://192.168.1.222:9091
- sonarr: http://192.168.1.222:8989
- radarr: http://192.168.1.222:7878