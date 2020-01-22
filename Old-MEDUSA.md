.

<p align="center">
  <a href="https://github.com/MHA-Team/PTS-Team/wiki" target="_blank"><img src="https://pgblitz.com/media/4-wiki-png.189/full" width="200"/>
  <a href="https://PTS/" target="_blank"><img src="https://pgblitz.com/media/5-plexguide-png.188/full" width="200"/>
  <a href="https://PTS/threads/plexguide-install-instructions.243/" target="_blank"><img src="https://pgblitz.com/media/1-install-png.191/full" width="200"/>
  <a href="https://github.com/MHA-Team/PTS-Team/wiki/PTS-Intro-&-Quick-FAQ-101" target="_blank"><img src="https://pgblitz.com/media/6-new-png.187/full" width="200"/>
  <a href="https://PTS/threads/your-discord-invite.769/" target="_blank"><img src="https://pgblitz.com/media/3-discord-png.190/full" width="200"/>
  <a href="https://PTS/dbtech-donate/monthly-developer-costs.1/donate" target="_blank"><img src="https://pgblitz.com/media/2-donation-png.192/full" width="200"/>
</p>

----

# Table of Contents: MEDUSA

* [Official Logo](https://github.com/MHA-Team/PTS-Team/wiki/MEDUSA#official-logo)
* [About MEDUSA](https://github.com/MHA-Team/PTS-Team/wiki/MEDUSA#about-medusa)
* [Installing via PlexGuide](https://github.com/MHA-Team/PTS-Team/wiki/MEDUSA#installing-medusa-via-PTS)
* [Configure MEDUSA: Newsgroups](https://github.com/MHA-Team/PTS-Team/wiki/MEDUSA#configure-medusa---newsgroups)
* [Configure MEDUSA: Torrents](https://github.com/MHA-Team/PTS-Team/wiki/MEDUSA#configure-medusa---torrents)
* [PTS Forum Support](https://github.com/MHA-Team/PTS-Team/wiki/MEDUSA#PTS-forum-support-medusa)

## Official Logo

<p align="center"><kbd><img src="https://pgblitz.com/media/snip20180429_9-png.96/full"></kbd></p>

<p align="right">
  <a href="https://github.com/MHA-Team/PTS-Team/wiki/MEDUSA#table-of-contents-medusa" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

## About MEDUSA

Medusa is a program that downloads your favorite TV shows, then processes and stores them in your library. And that is all fully automated! Just set it up and as soon as there is a new episode released it gets downloaded. Medusa is your ultimate PVR!

* Project GITHUB: https://github.com/pymedusa/MEDUSA
* Contributors: https://github.com/pymedusa/Medusa/graphs/contributors

<p align="right">
  <a href="https://github.com/MHA-Team/PTS-Team/wiki/MEDUSA#table-of-contents-medusa" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

<p align="center"><kbd><img src="https://pgblitz.com/media/snip20180429_10-png.97/full"></kbd></p>

<p align="right">
  <a href="https://github.com/MHA-Team/PTS-Team/wiki/MEDUSA#table-of-contents-medusa" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

## Accessing MEDUSA via PlexGuide

Once deployed via Docker, you can access MEDUSA through:
* https://medusa.yourdomain.com
* https://yourdomain.com:8081
* http://ipv4address:8081
<p align="right">

<p align="right">
  <a href="https://github.com/MHA-Team/PTS-Team/wiki/MEDUSA#table-of-contents-medusa" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

## Installing MEDUSA via PTS

### STEP 1: Launch PlexGuide

Select the following options once PTS is loaded: PTS Application Suite > Managers > MEDUSA

<p align="center"><kbd><img src="https://pgblitz.com/media/snip20180420_51-png.44/full"></kbd></p>

----

### STEP 2: MEDUSA Addresses

Visit HMEDUSA via the following address provided to you!

<p align="center"><kbd><img src="https://pgblitz.com/media/snip20180420_52-png.45/full"></kbd></p>

----

<p align="right">
  <a href="https://github.com/MHA-Team/PTS-Team/wiki/MEDUSA#table-of-contents-medusa" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

## Configure MEDUSA - Newsgroups

- Click Gears Icon

- Click General Tab
  - Misc Tab
    - Show Root Directories: Added /tv/tv or /tv/where-your-shows-are
    - Save Changes
  - Interface Tab
    - HTTP User & Password: Set one, do not forget it!
- Save Changes Very Bottom

- Search Settings Tab
  - Episode Search Tab
    - Forced Back Log Search: 14 Days
    - Daily Search Frequency: 20 Minutes
    - Usenet Retention: 3000
    - Search Filters: Add anything you do not want
  - NZB Search
    - Enable Search NZB Providers
    - Send NZB Files to NZBGET or SAB
    - Configure your SAB or NZB info accordingly and test
    - Any tv categories, leave as tv: tv
  - Torrent Search
    - If NZB only, turn this off

- Post Processing
  - Post Processing Tab
    - Enable
    - Post Processing Directory
      - If Using NZBGET :  /downloads/nzbget/completed/tv
      - If Using SABNZBD:  /downloads/sab/complete/tv
    - Processing Method: Move
    - Auto Post Processing: 10 Minutes
    - Rename Episodes: On
    - Save Changes
  - Episodes Naming:
    - If you want it by Season/Folder (as Sonnar):
      - Select Custom (Use Below, modified to make it better)
      - Season %S/%SN S%0SE%0E %QN

- HIT SAVE and Go Find Your Shows

<p align="right">
  <a href="https://github.com/MHA-Team/PTS-Team/wiki/MEDUSA#table-of-contents-medusa" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

## Configure MEDUSA - Torrents

Needs Help

<p align="right">
  <a href="https://github.com/MHA-Team/PTS-Team/wiki/MEDUSA#table-of-contents-medusa" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

----

## PTS Forum Support: MEDUSA

https://PTS/forums/PTS-3rd-party-programs.148/

<p align="right">
  <a href="https://github.com/MHA-Team/PTS-Team/wiki/MEDUSA#table-of-contents-medusa" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

----

[![N|Demo](https://pgblitz.com/media/PTSdemo-png.16/full)](https://PTS)

[![N|Solid](https://camo.githubusercontent.com/348b82630f4f5be3c775c9caed3bb5765b0b3018/687474703a2f2f692e696d6775722e636f6d2f785370773438322e706e67)](https://PTS/forums/PTS-scripting.94/) [![N|Solid](https://camo.githubusercontent.com/653f9f8e115242dddb8f6282d17c8ef550844294/687474703a2f2f692e696d6775722e636f6d2f6d464f304f75582e706e67)](https://PTS/forums/development.14/)
