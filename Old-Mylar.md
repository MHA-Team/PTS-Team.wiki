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

Mylar is

### Accessing Mylar
http://ipv4:xxx
http://yourdomain:xxx
Traefik V1 & V2: https://mylar.domain.com
Traefik V2 Additional: None

## Installing Mylar through PlexGuide

1. Loadup PlexGuide and visit the PTS Program Suite
2. Select > xxx
3. Mylar will install
4. Visit Mylar according to the display

## General Configuration

**Note:** MAKE SURE TO HIT SAVE AFTER EACH TAB

* You want to click the "Gears" Icon at the top right of the page.
* Click the "Web Interface" tab.
  * Add a http username and password(testing https).
  * Paste your Comic Vine API Key into the API Section.
  * Set your "Comic Location Path" to /unionfs/comics/
* Click the "Download Settings" tab.
  * Enter your usenet or Torrents details.
     * For Deluge, first go to your Deluge preferences "Daemon" tab and check "Allow Remote Connections". Copy the port number.
     * In your Mylar preferences for deluge host port enter `deluge:<port number>`
     * Copy the username and password generated for you at `/opt/appdata/deluge/auth` or add your own and restart deluge.
     * Enter this username and password into your mylar preferences, save and restart mylar.
* Click the "Search Providers" tab.
  * Add your search provider details, if your provider doesn't appear on the left(not many do) you can tick "Use Newznab" and add your details there, don't forget to tick enabled.
  * Click the "Quality & Post Processing" tab(these are my settings, play around with what works for you).
  * Quality: Whichever - Just get it.
  * No minimum or maximum file size.
  * Duplicate Handling Retain based on "Filesize"
  * Duplicate dump folder un-ticked.
  * Failed Download Handling un-ticked(Should probably be ticked).
  * Post-Processing enabled.
  * "When Post-Processing" Move, If using torrents this should be copy or hardlink.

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
