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

# Table of Contents: SickRage

* [Official Logo](https://github.com/MHA-Team/PTS-Team/wiki/SickRage#official-logo)
* [About SickRage](https://github.com/MHA-Team/PTS-Team/wiki/SickRage#about-sickrage)
* [Installing via PlexGuide](https://github.com/MHA-Team/PTS-Team/wiki/SickRage#installing-sickrage-via-PTS)
* [Configure SickRage: Newsgroups](https://github.com/MHA-Team/PTS-Team/wiki/SickRage#configure-sickrage---newsgroups)
* [Configure SickRage: Torrents](https://github.com/MHA-Team/PTS-Team/wiki/SickRage#configure-sickrage---torrents)
* [PTS Forum Support](https://github.com/MHA-Team/PTS-Team/wiki/SickRage#PTS-forum-support-sickrage)

## Official Logo

<p align="center"><kbd><img src="https://pgblitz.com/media/sickrage-png.95/full"></kbd></p>

<p align="right">
  <a href="https://github.com/MHA-Team/PTS-Team/wiki/SickRage#table-of-contents-sickrage" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

## About SickRage

SickRage is a PVR for Usenet and BitTorrent users. It can monitor multiple RSS feeds for new episodes of your favorite shows and will grab, sort and rename them. It can also be configured to automatically uPTSrade the quality of files already downloaded when a better quality format becomes available.

* Main Website: https://sickrage.github.io/
* Project GITHUB: https://github.com/SickRage/SickRage
* Contributors: https://github.com/SickRage/SickRage/graphs/contributors
* Donate to SickRage: https://github.com/SickRage/SickRage/wiki/Donations

<p align="right">
  <a href="https://github.com/MHA-Team/PTS-Team/wiki/SickRage#table-of-contents-sickrage" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

<p align="center"><kbd><img src="https://pgblitz.com/media/snip20180429_8-png.94/full"></kbd></p>

<p align="right">
  <a href="https://github.com/MHA-Team/PTS-Team/wiki/SickRage#table-of-contents-sickrage" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

## Accessing SickRage via PlexGuide

Once deployed via Docker, you can access SickRage through:
* https://sickrage.yourdomain.com
* https://yourdomain.com:8081
* http://ipv4address:8081
<p align="right">

<p align="right">
  <a href="https://github.com/MHA-Team/PTS-Team/wiki/SickRage#table-of-contents-sickrage" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

## Installing SickRage via PTS

### STEP 1: Launch PlexGuide

Select the following options once PTS is loaded: PTS Application Suite > Managers > SickRage

<p align="center"><kbd><img src="https://pgblitz.com/media/snip20180420_51-png.44/full"></kbd></p>

----

### STEP 2: SickRage Addresses

Visit HSickRage via the following address provided to you!

<p align="center"><kbd><img src="https://pgblitz.com/media/snip20180420_52-png.45/full"></kbd></p>

----

<p align="right">
  <a href="https://github.com/MHA-Team/PTS-Team/wiki/SickRage#table-of-contents-sickrage" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

## Configure SickRage - Newsgroups

** Note: Sickrage is somewhat complicated; recommended to use Sonarr)

#### General Tab

- Misc
  - Show Root Directories
  - New
  - Add/unionfs/zilch/tv
  - Save Changes
- Interface
  - HTTP Username: Set it and do not forget
  - HTTP Password: Set it and do not forget
  - Save Changes

#### Search Settings

- Episode Search
  - Randomize Providers (Optional - I turn on)
  - Check Propers: 4 Hours
  - Backlog Search: 14
  - Daily Search Frequency: 20
  - Usenet Retention: 3000
  - Ignore Language *: add fr
  - Use Failed Downloads: Check [On]
  - Delete Failed: Check [On]
  - Save Changes
- NZB Search
  - Search NZBs: Check [On]
  - Send .nzb files to SAB or NZBGET (configure accordingly)
  - Save Changes
- Torrent Search
  - Enable Torrent Search: Turn Off
  - Save Changes

#### Search Providers

- Provider Priorities
  - Turn on the providers you have
  - (Note, you will add other ones you own)
  - Save Changes
- Provider Options
  - Skip
- Configure Custom Newznab Providers (More Friendly with Sonnar)
  - Select Provider
  - For ones you have, fill out there info
  - For ones not listed, under select provider, select add new provider
  - Save Changes
- Provider Priorities
  - Go back and turn on any providers not checked or ones you added.
  - Save Changes

<p align="right">
  <a href="https://github.com/MHA-Team/PTS-Team/wiki/SickRage#table-of-contents-sickrage" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

## Configure SickRage - Torrents

- Needs Help -

<p align="right">
  <a href="https://github.com/MHA-Team/PTS-Team/wiki/SickRage#table-of-contents-sickrage" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

----

## PTS Forum Support: SickRage

https://PTS/forums/PTS-3rd-party-programs.148/

<p align="right">
  <a href="https://github.com/MHA-Team/PTS-Team/wiki/SickRage#table-of-contents-sickrage" target="_blank"><img src="https://pgblitz.com/media/8-top-png.36/full" width="200"/>
</p>

----

[![N|Demo](https://pgblitz.com/media/PTSdemo-png.16/full)](https://PTS)

[![N|Solid](https://camo.githubusercontent.com/348b82630f4f5be3c775c9caed3bb5765b0b3018/687474703a2f2f692e696d6775722e636f6d2f785370773438322e706e67)](https://PTS/forums/PTS-scripting.94/) [![N|Solid](https://camo.githubusercontent.com/653f9f8e115242dddb8f6282d17c8ef550844294/687474703a2f2f692e696d6775722e636f6d2f6d464f304f75582e706e67)](https://PTS/forums/development.14/)
