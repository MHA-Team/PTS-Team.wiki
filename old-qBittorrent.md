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

# qBittorrent Setup Guide

###  This is a setup guide for qBittorrent. The guide is made so that the torrents do NOT seed after being downloaded and are being paused. This is so that Radarr can detect the torrent and delete it! You can tweak these settings however you like, except the directories, the docker container will not work if the proper directories are not set!

1. Click Tools --> Settings or directly click on the wrench & screwdriver icon on the toolbar. 
- <br> </br>
![](https://pgblitz.com/media/step-1-png.178/full)

2. The settings window will open. The download and temporary downloads directory should be automatically put in. If not input the following: 
   *  /qbittorrent/Downloads (CaSE_SenSItiVE, this is for the completed downloads)
   *  /qbittorrent/Downloads/temp (CaSE_SenSItiVE, this is for the temporary download location)
      * BEWARE! Temporary download location may result in Radarr giving permission errors! Will work on a fix on the 
        future. I prefer to have mine turned off! 
  - Make sure that you copy the settings that are marked in the picture! 
<br> </br>
![](https://pgblitz.com/media/step-2-fix-png.183/full)

3. Press on "Connection" on the settings-window toolbar. 
   *  Then change the "Port used for incoming connections" to 6881
   *  Uncheck the four boxes that are marked in the picture.
  - Make sure that you copy the settings that are marked in the picture!
<br> <br>
![](https://pgblitz.com/media/step-3-png.180/full)

4. Press on "Speed" on the settings-window toolbar.
   *  Uncheck the boxes that are marked in the picture.
  - Make sure that you copy the settings that are marked in the picture!
<br> <br>
![](https://pgblitz.com/media/step-4-png.181/full)

5. Press on "Bittorrent" on the settings-window toolbar.
   * Check "Torrent Queuering"
     * Input desired numbers.
   * Check "Do not count slow torrents in these limits"
   * Check "Seed torrents until their ratio reaches ..."
     * Type in "0" instead of "1"
     * Choose "Pause them" from the drop down
  - Make sure that you copy the settings that are marked in the picture!
<br> <br>
![](https://pgblitz.com/media/step-5-png.182/full)

6. Press "Save"