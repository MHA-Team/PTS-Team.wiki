# Clone Clean Command Cheat Sheet
### CloneClean status
`service cloneclean status`

### CloneClean test
`find "$(cat /var/plexguide/server.hd.path)/downloads/nzb" -mindepth 1 -type f -amin +"$(cat /var/plexguide/cloneclean.nzb)" -print`

### Time for CloneClean to remove nzb or torrents
**Time is in minutes 600 = 10 Hrs, 1800 = 30 hrs**

`cat /var/plexguide/cloneclean.nzb`

`cat /var/plexguide/cloneclean.torrent`

### CloneClean Order of Operations (also shows which extensions cloneclean removes)
`cat /opt/pgclone/scripts/cloneclean.sh`

### Stop CloneClean Service
`sudo service cloneclean stop`

### Kill CloneClean and print running PID
`sudo pkill -f /opt/pgclone/scripts/cloneclean.sh   && ps -ef | grep -v grep | grep -w cloneclean | awk '{print $2}'`

### Restart CloneClean (needed if you change any settings)
`sudo service cloneclean restart`
 
### Display CloneClean running PID
`ps -ef | grep -v grep | grep -w cloneclean | awk '{print $2}'`
 
### Kill CloneClean Processes
`sudo pkill -f /opt/pgclone/scripts/cloneclean.sh`

### Disable CloneClean**
`sudo systemctl stop cloneclean.service && sudo systemctl disable cloneclean.service`
