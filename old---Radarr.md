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

# Table of Contents: Radarr

* [Official Logo](https://github.com/PTS-Team/PTS-Team/wiki/Radarr#official-logo)
* [About Radarr](https://github.com/PTS-Team/PTS-Team/wiki/Radarr#about-radarr)
* [Installing via PlexGuide](https://github.com/PTS-Team/PTS-Team/wiki/Radarr#installing-radarr-via-PTS)
* [Configure Radarr: Newsgroups](https://github.com/PTS-Team/PTS-Team/wiki/Radarr#configure-radarr---newsgroups)
* [Configure Radarr: Torrents](https://github.com/PTS-Team/PTS-Team/wiki/Radarr#configure-radarr---torrents)
* [PTS Forum Support](https://github.com/PTS-Team/PTS-Team/wiki/Radarr#PTS-forum-support-radarr)

## Official Logo

<p align="center"><kbd><img src="https://pgblitz.com/media/radarr-png.92/full"></kbd></p>

<p align="right">
  <a href="https://github.com/PTS-Team/PTS-Team/wiki/Radarr#table-of-contents-radarr" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

## About Radarr

Radarr is a PVR for Usenet and BitTorrent users. It can monitor multiple RSS feeds for new episodes of your favorite shows and will grab, sort and rename them. It can also be configured to automatically uPTSrade the quality of files already downloaded when a better quality format becomes available.

* Main Website: https://radarr.tv
* Project GITHUB: https://github.com/Radarr/Radarr
* Contributors: https://github.com/Radarr/Radarr/graphs/contributors
* Donate to Radarr: https://radarr.tv/donate

<p align="right">
  <a href="https://github.com/PTS-Team/PTS-Team/wiki/Radarr#table-of-contents-radarr" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

<p align="center"><kbd><img src="https://pgblitz.com/media/demoradarr-jpg.93/full"></kbd></p>

<p align="right">
  <a href="https://github.com/PTS-Team/PTS-Team/wiki/Radarr#table-of-contents-radarr" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

## Accessing Radarr via PlexGuide

Once deployed via Docker, you can access Radarr through:
* https://radarr.yourdomain.com
* https://yourdomain.com:7878
* http://ipv4address:7878
<p align="right">

<p align="right">
  <a href="https://github.com/PTS-Team/PTS-Team/wiki/Radarr#table-of-contents-radarr" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

## Installing Radarr via PTS

### STEP 1: Launch PlexGuide

Select the following options once PTS is loaded: PTS Application Suite > Managers > Radarr

<p align="center"><kbd><img src="https://pgblitz.com/media/snip20180420_51-png.44/full"></kbd></p>

----

### STEP 2: Radarr Addresses

Visit HRadarr via the following address provided to you!

<p align="center"><kbd><img src="https://pgblitz.com/media/snip20180420_52-png.45/full"></kbd></p>

----

<p align="right">
  <a href="https://github.com/PTS-Team/PTS-Team/wiki/Radarr#table-of-contents-radarr" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

## Configure Radarr - Newsgroups

Follow the steps in order to ensure the successful configuration of Radarr!

### Turning on Advanced Settings
  * Click Settings in the Upper Right Corner
  * Change [ Advanced Settings ] to Shown and Click Save

### Media Management Tab
  * Rename Movies:  Yes
  * Analyze Video Files:  No
  * Click [Save] in the Upper Right Corner

### Profiles Tab & Quality Tabs
  * Recommend to keep the [Any] Profile
  * Make your adjusts for the [Any] Profile

### Adjust Quality
  * Not adjusting the max may result in downloading 15GB files
  * Not adjusting the minimum size may result in 300MB 1080P files

### Indexers Tab
  * Require At Least 1 Indexer
  * Optional To disable download of 3D movie files.
  * Restrictions: Must not contain, 3D, 3d,SBS,sbs.

### Download Client Tab
  * Select SABNZBD and turn this one on
  * Name: SABNZBD
  * Host: Domain or IPv4 Address (do not use localhost)
  * Port: 8090
  * API Key: Visit SABNZBD @ http://your-address:8090/sabnzbd/config/general/ and retrieve the API key
  * Username: If you created one in SABNZBD, put it here; otherwise leave blank
  * Password: If you created one in SABNZBD, put it here; otherwise leave blank
  * Category: Movies
  * Recent Priority: High
  * Older Priority: Normal or Low

### How To Add Movies

* Click the + Add Movies
* [Click] Bulk Import Movies (can take awhile) (only applies if you have stuff on your G-Drive)
* [Location] If existing on disk, should be /unionfs/movies/
* [Click] and then scroll down and click the [OK]
* Let it load, can take awhile if you have many, if not; proceed
* Once loaded, click the green check. After this, you're good in setting your movie location (where they currently are)

<p align="right">
  <a href="https://github.com/PTS-Team/PTS-Team/wiki/Radarr#table-of-contents-radarr" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

## Configure Radarr - Torrents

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
  <a href="https://github.com/PTS-Team/PTS-Team/wiki/Radarr#table-of-contents-radarr" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

----

## PTS Forum Support: Radarr

https://PTS/forums/PTS-3rd-party-programs.148/

<p align="right">
  <a href="https://github.com/PTS-Team/PTS-Team/wiki/Radarr#table-of-contents-radarr" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

----

_Visit our Website By Click the Picture Below!_
[![N|Demo](https://pgblitz.com/media/PTSdemo-png.16/full)](https://PTS)

[![N|Solid](https://camo.githubusercontent.com/348b82630f4f5be3c775c9caed3bb5765b0b3018/687474703a2f2f692e696d6775722e636f6d2f785370773438322e706e67)](https://PTS/forums/PTS-scripting.94/) [![N|Solid](https://camo.githubusercontent.com/653f9f8e115242dddb8f6282d17c8ef550844294/687474703a2f2f692e696d6775722e636f6d2f6d464f304f75582e706e67)](https://PTS/forums/development.14/)
