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

**Questions About Disk Space?** Visit: https://PTS/forums/servers.144/

Make sure that you have enough disk space and that your disk is setup correctly. Some providers will set you up in bad ways, especially if you have a RAID array. One user reported they only had 14GB of disk space (yes, you RABBIT). Inspecting it, the provider made his boot disk /dev/root. Seems like that's a good thing right? Wrong... that folder truly had 20GB of space, while the rest of his 1.7TB was locked in another /dev/md4 folder. The mistake, setting up the disk incorrectly. If you are installing this in a VM or through wholesaleinternet (and some other providers, you will not have any problems with any default settings).

To check your diskspace, type:

`df -h`

You'll see something like this (example of a Wholesale Internet Server):


<img src="https://pgblitz.com/media/snip20180413_269-png.7/full">


Pay attention to the space that you have. The easiest way to find out what disk you're using in my limited experience is to is to install PlexGuide, then install SABNZBD/NZBget. Open SABNZBD/NZBget and if the DiskSpace doesn't look right, it is you.  Take note that if your utilizing PLEXDRIVE 4 and you run out of diskspace, PLEXDRIVE 4 will dismount (experience) and PLEX will start deleting content from itself due to assuming the drive is empty.

Our SCRIPT has nothing to do with your DISK SPACE.

----

_Visit our Website By Click the Picture Below!_
[![N|Demo](https://pgblitz.com/media/PTSdemo-png.16/full)](https://PTS)

[![N|Solid](https://camo.githubusercontent.com/348b82630f4f5be3c775c9caed3bb5765b0b3018/687474703a2f2f692e696d6775722e636f6d2f785370773438322e706e67)](https://PTS/forums/PTS-scripting.94/) [![N|Solid](https://camo.githubusercontent.com/653f9f8e115242dddb8f6282d17c8ef550844294/687474703a2f2f692e696d6775722e636f6d2f6d464f304f75582e706e67)](https://PTS/forums/development.14/)
