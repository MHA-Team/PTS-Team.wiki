.

<p align="center">
  <a href="https://github.com/PTS-Team/PTS-Team/wiki" target="_blank"><img src="https://pgblitz.com/media/4-wiki-png.189/full" width="200"/>
  <a href="https://PTS/" target="_blank"><img src="https://pgblitz.com/media/5-plexguide-png.188/full" width="200"/> 
  <a href="https://PTS/threads/plexguide-install-instructions.243/" target="_blank"><img src="https://pgblitz.com/media/1-install-png.191/full" width="200"/> 
  <a href="https://github.com/PTS-Team/PTS-Team/wiki/PTS-Intro-&-Quick-FAQ-101" target="_blank"><img src="https://pgblitz.com/media/6-new-png.187/full" width="200"/> 
  <a href="https://PTS/threads/your-discord-invite.769/" target="_blank"><img src="https://pgblitz.com/media/3-discord-png.190/full" width="200"/> 
  <a href="https://PTS/dbtech-donate/monthly-developer-costs.1/donate" target="_blank"><img src="https://pgblitz.com/media/2-donation-png.192/full" width="200"/> 
</p>

----

* Runs Ansible - Rerun Container - Less Configuration Required - Folders Configured For You!
* If using older config, please delete old one: sudo rm -r /opt/appdata/nzbget/nzbget.conf

## Configurations

_**PLEASE ASSIST WITH THIS WRITEUP! Login and click edit wiki in upper right**_

- Visit: http://your-ip-or-domain:6789

**- Credentials**
  - None Required

**Settings:**=
 <img src="http://image.ibb.co/hGavjb/Screen_Shot_2017_12_06_at_14_04_01.png" alt="NZBGet settings"/>

- News Server: Configure your news server here
  - Port: 563 or 443 for security
  - Encryption: Turn to [ ON ]
  - Enter all your other basic info, server link, username and password
  - When finished, click test server
  - Save All Changes When Finished

- Security > User
  - Change Username & Password
  - Save All Changes When Finished

- Categories (You need TV & Movies)
   - movies
     - For Dest: /completed/movies
   - tv
     - For Dest: /completed/tv

- Download Queue (Optional)
  - Recommend to set diskspace to 25000 MB (which 25GB) so you do not run out of room
  - If so, goto scheduler and set at least 4 schedulers for every 6 hours to un-pause the server (this results in downloading agian)


------------- NOT WORKING - NEEDS TO BE VALIDATED

**M4V Converter** (Optional)

This script is designed to convert your media to a universal mp4 format with support for automation when combined with NZBGet/SABnzbd and many options to customize. Avoid transcoding and support native playback across all devices with Plex.

What does it do exactly? It converts your media to a universal format. Why? Plex! Plex transcodes anything a client cannot play normally but transcoding is a CPU intensive task and if your CPU falls short, soon after the client will begin to buffer. By using this script you will eliminate transcoding or at least cut down on it.

`git clone https://github.com/Digiex/M4V-Converter.git` <br>
`cd M4V-Converter` <br>
`sudo ./install_ffmpeg.sh` (this can take a while) <br>
`mv M4V-Converter/M4V-Converter.sh /mnt/nzbget/scripts/M4V-Converter.sh` <br>

Go to settings, you will see a new M4V convertor option in the bottom of the menu. If the option isn't available, check the ScriptsDir setting under Settings -> Paths. Make sure it's set to /scripts.

The default settings are fine to convert, but you can change settings to your likings.

Don't forget to enable the script in the Extensions Script menu and save nzbget.

.

<p align="center">
  <a href="https://github.com/PTS-Team/PTS-Team/wiki" target="_blank"><img src="https://pgblitz.com/media/4-wiki-png.189/full" width="200"/>
  <a href="https://PTS/" target="_blank"><img src="https://pgblitz.com/media/5-plexguide-png.188/full" width="200"/> 
  <a href="https://PTS/threads/plexguide-install-instructions.243/" target="_blank"><img src="https://pgblitz.com/media/1-install-png.191/full" width="200"/> 
  <a href="https://github.com/PTS-Team/PTS-Team/wiki/PTS-Intro-&-Quick-FAQ-101" target="_blank"><img src="https://pgblitz.com/media/6-new-png.187/full" width="200"/> 
  <a href="https://PTS/threads/your-discord-invite.769/" target="_blank"><img src="https://pgblitz.com/media/3-discord-png.190/full" width="200"/> 
  <a href="https://PTS/dbtech-donate/monthly-developer-costs.1/donate" target="_blank"><img src="https://pgblitz.com/media/2-donation-png.192/full" width="200"/> 
</p>

----

<p align="center">
  <img src="https://raw.githubusercontent.com/Admin9705/PlexGuide.com-The-Awesome-Plex-Server/Version-5/scripts/plexguide-logo5.PNG" alt="PlexGuide.com Logo"/>
</p>

```sh
cd /home/$USER
### Takes you to the current user’s home directory
```

```sh
~
### Takes you to the current user’s home directory
```

```sh
sudo <command>
### execute <command> with root privileges [you will be asked for your password]
```

```sh
mkdir myprettyfolder
### Makes a directory called myprettyfolder (example)
```

```sh
rm file.txt
### Removes a file in the current directory called file.txt
```

```sh
rm -f file.txt
### Removes a file in the current directory called file.txt
### the '-f' flag deletes the file WITHOUT ASKING FOR CONFIRMATION
### '-f' stands for 'force'
```

```sh
rm fi*
### Removes all files that start with fi in the current directory
```

```sh
rm -r fi*
### Removes all files AND DIRECTORIES that start with fi in the current directory
### Contents of directories starting with "fi" will also be removed.
### '-r' means 'recursive'
```

```sh
sudo su
### Switch to root
```

```sh
exit
### Return to your regular user (after using sudo su to become root user)
```

```sh
clear
### Clear the current screen
```

```sh
bash myscript.sh
### Execute the bash script called myscript.sh in current directory
```

```sh
chmod myscript.sh 777
### Allow all permissions for all groups (bad practice)
```

```sh
chmod +x myscript.sh
### Allows the script to be executed when called upon
```

```sh
sudo reboot
### Reboot your server
```

```sh
sudo systemctl status sonarr
### Check on the service called 'Sonarr'
```

```sh
sudo systemctl restart sonarr
### Restarts the service called 'Sonarr'
```

```sh
sudo docker rm -f portainer
### An example of moving a specific container by names
```
```sh
stat /path/to/file
### An example of seeing folder ownership and groups easily
```

----

_Visit our Webite by Clicking the Picture Below!_


[![N|Demo](https://pgblitz.com/media/PTSdemo-png.16/full)](https://PTS)


[![N|Solid](https://camo.githubusercontent.com/348b82630f4f5be3c775c9caed3bb5765b0b3018/687474703a2f2f692e696d6775722e636f6d2f785370773438322e706e67)](https://PTS/forums/PTS-scripting.94/) [![N|Solid](https://camo.githubusercontent.com/653f9f8e115242dddb8f6282d17c8ef550844294/687474703a2f2f692e696d6775722e636f6d2f6d464f304f75582e706e67)](https://PTS/forums/development.14/)
