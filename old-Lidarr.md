.

<p align="center">
  <a href="https://github.com/PTS-Team/PTS-Team/wiki" target="_blank"><img src="https://pgblitz.com/media/4-wiki-png.189/full" width="200"/>
  <a href="https://PTS/" target="_blank"><img src="https://pgblitz.com/media/5-plexguide-png.188/full" width="200"/>
  <a href="https://PTS/threads/plexguide-install-instructions.243/" target="_blank"><img src="https://pgblitz.com/media/1-install-png.191/full" width="200"/>
  <a href="https://github.com/PTS-Team/PTS-Team/wiki/PTS-Intro-&-Quick-FAQ-101" target="_blank"><img src="https://pgblitz.com/media/6-new-png.187/full" width="200"/>
  <a href="https://PTS/threads/your-discord-invite.769/" target="_blank"><img src="https://pgblitz.com/media/3-discord-png.190/full" width="200"/>
  <a href="https://PTS/dbtech-donate/monthly-developer-costs.1/donate" target="_blank"><img src="https://pgblitz.com/media/2-donation-png.192/full" width="200"/>
</p>

---

# Table of Contents: Lidarr

* [Official Logo](https://github.com/PTS-Team/PTS-Team/wiki/Lidarr#official-logo)
* [About Lidarr](https://github.com/PTS-Team/PTS-Team/wiki/Lidarr#about-lidarr)
* [Installing via PlexGuide](https://github.com/PTS-Team/PTS-Team/wiki/Lidarr#installing-lidarr-via-PTS)
* [Configure Lidarr: Newsgroups](https://github.com/PTS-Team/PTS-Team/wiki/Lidarr#configure-lidarr---newsgroups)
* [Configure Lidarr: Torrents](https://github.com/PTS-Team/PTS-Team/wiki/Lidarr#configure-lidarr---torrents)
* [PTS Forum Support](https://github.com/PTS-Team/PTS-Team/wiki/Lidarr#PTS-forum-support-lidarr)

## Official Logo

<p align="center"><kbd><img src="https://pgblitz.com/media/lidarr-png.90/full"></kbd></p>

<p align="right">
  <a href="https://github.com/PTS-Team/PTS-Team/wiki/Lidarr#table-of-contents-lidarr" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

## About Lidarr

Lidarr is a music collection manager for Usenet and BitTorrent users. It can monitor multiple RSS feeds for new tracks from your favorite artists and will grab, sort and rename them. It can also be configured to automatically uPTSrade the quality of files already downloaded when a better quality format becomes available.

* Main Website: http://lidarr.audio
* Project GITHUB: https://github.com/lidarr/Lidarr
* Contributors: https://github.com/lidarr/Lidarr/graphs/contributors
* Donate to Lidarr: https://opencollective.com/lidarr

<p align="right">
  <a href="https://github.com/PTS-Team/PTS-Team/wiki/Lidarr#table-of-contents-lidarr" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

<p align="center"><kbd><img src="https://pgblitz.com/media/lidarr-jpg.88/full"></kbd></p>

<p align="right">
  <a href="https://github.com/PTS-Team/PTS-Team/wiki/Lidarr#table-of-contents-lidarr" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

## Accessing Lidarr via PlexGuide

Once deployed via Docker, you can access Lidarr through:
* https://lidarr.yourdomain.com
* https://yourdomain.com:8989
* http://ipv4address:8989
<p align="right">

<p align="right">
  <a href="https://github.com/PTS-Team/PTS-Team/wiki/Lidarr#table-of-contents-lidarr" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

## Installing Lidarr via PTS

### STEP 1: Launch PlexGuide

Select the following options once PTS is loaded: PTS Application Suite > Managers > Lidarr

<p align="center"><kbd><img src="https://pgblitz.com/media/snip20180420_51-png.44/full"></kbd></p>

----

### STEP 2: Lidarr Addresses

Visit HLidarr via the following address provided to you!

<p align="center"><kbd><img src="https://pgblitz.com/media/snip20180420_52-png.45/full"></kbd></p>

----

<p align="right">
  <a href="https://github.com/PTS-Team/PTS-Team/wiki/Lidarr#table-of-contents-lidarr" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

## Configure Lidarr - Newsgroups

Follow the steps in order to ensure the successful configuration of Lidarr!

* Settings: Click in the upper right
  * Advanced Settings: Turn on, far right, flip on and [Click] save
* Media Management Tab
* Rename Episodes: Flip to yes
* Analyse Video Files: Flip to no (if you forget, you will hit the 24hr Google Ban all the time)
* [Click] save changes at the top right
* Profiles Tab - >> This is just a recommendation <<
  * Keep the (Any) profile, delete the rest. To delete, click the profiles and [Click] the delete button
  * [Click] Any (the settings below are recommended)
  * Cutoff WEBDL-720p
  * Qualities - Follow the order and have the ones listed below on; not listed... keep off (recommendation)
    * Bluray-1080p
    * Bluray-720p
    * WEBDL-1080p
    * HDTV-1080p
    * HDTV-720p
    * DVD
    * WEBDL-480p
    * SDTV
    * Unknown
  * [Click] save changes at top right
* Indexers Tab: You will need at least one provider
* SABNZBD or NZBGET: Turn this one on
  * Name: SABNZBD or NZBGET
  * Host: Domain or IPV4 Address (do not use local host)
  * Port: 8090 (for SABNZB) or 6789 (for NZBGET)
  * API Key:
    * For SABNZBD - http://YOURIP-Domain:8090/sabnzbd/config/general/ and get the API KEY For
    * NZBGET - No API Key Needed
  * Username: If you made a username in SAB, then put it here; otherwise leave blank
  * Password: If you made a password in SAB, then put it here; otherwise leave blank
  * Category: TV
  * Recent Priority: Hight
  * Older Priority: Normal or Low (if you love TV downloads more than movies; make normal)
  * [Click] Test - if having problems, check your IP, port, username and etc. Trust me, it's you.
  * [Click] Save - if all is well
* General Tab:
  * Security:
    * Authentication:
    * Forms (Login Page)
      * Username: remember it
      * Password: remember it
* Automatic: On
* [Click] save changes at top right
* Series Icon: [Click] at the top
* Either click Import (if you have shows) or Add Series (if you don't or want more)
* If your rclone is working, then when you add a path... it
* Should be: /unionfs/tv/ (May Take a Minute)
* [Click] Ok at the very bottom
* In the future if you have shows already and you click import, click the TV Folder under RECENT

<p align="right">
  <a href="https://github.com/PTS-Team/PTS-Team/wiki/Lidarr#table-of-contents-lidarr" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

## Configure Lidarr - Torrents

* Make sure under Settings -> Media Management you have "Analyze" video files" turned OFF
* Also enable renaming of episodes.
* Indexer
* For torrents from providers like IPT you will need to use Jackett(refer to Jackett setup)
* Select Torznab.

* Paste in your URL you got from Jackett(click Copy Torznab Feed on the Indexer from Jackett you want)
* Paste in your API Key (copy the API key from Jackett at the top left)
* Click Save
* On the "Download Client" tab we will add rutorrent or deluge. RUTORRENT:
* Click the add symbol and add click rtorrent.
* Give it a name
* For host give it an ip address or domain name.(you can try localhost here but sometimes that doesn't work.)
* Port: 8999 (write down your port when doing the rtorrent container install it might be different to mine.)
* URL Path leave it as is.
* Then click test. If successful congrats! If it is not then try a different Host and make sure your port is correct.

<p align="right">
  <a href="https://github.com/PTS-Team/PTS-Team/wiki/Lidarr#table-of-contents-lidarr" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

----

## PTS Forum Support: Lidarr

https://PTS/forums/PTS-3rd-party-programs.148/

<p align="right">
  <a href="https://github.com/PTS-Team/PTS-Team/wiki/Lidarr#table-of-contents-lidarr" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

----

_Visit our Website By Click the Picture Below!_
[![N|Demo](https://pgblitz.com/media/PTSdemo-png.16/full)](https://PTS)

[![N|Solid](https://camo.githubusercontent.com/348b82630f4f5be3c775c9caed3bb5765b0b3018/687474703a2f2f692e696d6775722e636f6d2f785370773438322e706e67)](https://PTS/forums/PTS-scripting.94/) [![N|Solid](https://camo.githubusercontent.com/653f9f8e115242dddb8f6282d17c8ef550844294/687474703a2f2f692e696d6775722e636f6d2f6d464f304f75582e706e67)](https://PTS/forums/development.14/)
