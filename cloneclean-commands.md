# Clone Clean Command Cheat Sheet


### cloneclean status

service cloneclean status


### cloneclean test

find "$(cat /var/plexguide/server.hd.path)/downloads/nzb" -mindepth 1 -type f -amin +"$(cat /var/plexguide/cloneclean.nzb)" -print 



### Time for cloneclean to remove nzb -- Time is in minutes 600=10Hrs
cat /var/plexguide/cloneclean.nzb


### Cloneclean Order of Operations
cat /opt/pgclone/scripts/cloneclean.sh

### Stop Cloneclean Service
sudo service cloneclean stop

### Kill Cloneclean and print running PID
sudo pkill -f /opt/pgclone/scripts/cloneclean.sh   && ps -ef | grep -v grep | grep -w cloneclean | awk '{print $2}'

### Restart Cloneclean
 sudo service cloneclean restart
 
 
### Display cloneclean running PID
 ps -ef | grep -v grep | grep -w cloneclean | awk '{print $2}'
 
 
 
### Kill cloneclean Processes
 sudo pkill -f /opt/pgclone/scripts/cloneclean.sh

### Disable cloneclean
sudo systemctl stop cloneclean.service && sudo systemctl disable cloneclean.service

