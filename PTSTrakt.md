_**Table of Contents**_

1. [Intro](#1-intro)
2. [How to Utilize](#2-how-to-utilize)
3. [Commands](#3-commands)
4. [Summary](#4-summary)
5. [FAQ Guide](#5-faq-guide) 

----
# 1. Intro

PTSTrakt is a seamless user experience tool developed by PlexGuide along with the modified use of Traktarr to provide an effortless installation! PTSTrakt does the following three basic things.

<p align="center">
<a href="https://github.com/PTS-Team/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/PTStrakt-demo.png" width="600"/>
</p>

* Provides a series of checkers to ensure that the user is able to install the program (sonarr and/or radarr)
* Provides a user intuitive interface that enables the user to install PTSTrakt from setup to deployment in under two minutes.
* Provides the user to utilize Traktarr, but with modified variables to enable hasty installation of the process (basically you do not need to be a Linux Guru to get this up and going).

# 2. How To Setup

Follow these steps to ensure that you deploy PTSTrakt successfully.

## a. First Things First

* Prior to deploying PTSTrakt, Radarr and/or Sonarr need to be deployed to prevent problems. PTSTrakt will stop the user from executing portions of PTSTrakt if the program targeted is not executed! Furthermore, the user needs to login to the programs and at least import or setup one TV show! Why? Because PTSTrakt will fail because it does not detect a drive! Users are not required to deploy both programs; just at least one!

* Next, GDrive and PTS users **must** have UnionFS deployed, meaning that the user needs to setup PTSMove, PTS, or PTSDrives deployed! This is required for the path set portion!

* Finally, keep in mind that if PTSTrakt is deployed and you wish to make changes; do so... but you must redeploy PTSTrakt again! If not, the changes made will never go into effect.

## b. Trakt API-Key

<p align="center">
<a href="https://github.com/PTS-Team/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/PTStrakt-keys.png" width="600"/>
</p>

To obtain the Trakt API, conduct the following steps:

* Visit [https://trakt.tv/oauth/applications](https://trakt.tv/oauth/applications)
* Click - [New Applications]
* Name - WhatEver You Like
* Redirect UI - https://google.com
* Permissions - Click /checkin and /scrobble
* Click - [Save App]
* Copy the Client ID & Secret for the Next Step!

## c. Sonarr Path / Radarr Path

In regards to the paths, ensure that you have PTSdrives, PTS, or PTSMove deployed! It's required for /unionfs unless r
Radarr and Sonarr are using mounts outside of unionfs!

<p align="center">
<a href="https://github.com/PTS-Team/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/PTStrakt-path.png" width="600"/>
</p>

For most users, the following paths would be:

Sonarr: ```/mnt/unionfs/tv```

Radarr: ```/mnt/unionfs/movies```

Note: If your paths are different after /unionfs, please enter it correctly! Once set and you decided to mass deploy PTSTrakt, many of your movies and tv shows will have the paths you set (meaning mistakes will cost you time).

## d. Sonarr Profile / Radarr Profile

The profile is simple to set. Listed are the default profiles!

<p align="center">
<a href="https://github.com/PTS-Team/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/PTStrakt-profile.png" width="600"/>
</p>

If you created your own profile, you may enter here; but be aware that everything is case sensitive. If you deploy a bad profile (which PTS cannot check for), you will have to correct everything accordingly! In most cases, it's easy to put Any and then adjust Any in both Sonarr/Radarr for simplification. 

## e. Deploy PTSTrak

Simple! Once everything is set, you can select this option. If both Sonarr and Radarr are not running, PTS will stop you! If you are running one of the programs, PTS will warn of the program that is not running and continue to deploy.

<p align="center">
<a href="https://github.com/PTS-Team/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/PTStrakt-deploy.png" width="600"/>
</p>

Please note that if you make any changes AFTER you deploy PTSTrakt, the program must be redeployed! If not, the user will be confused on why the changes did not apply!

# 3. Commands

To execute the PTSTrakt commands, please [[click here|PTSTrakt Commands]]

# 4. Summary

Utilizing PTSTrakt is simple. Just setup, run, and go. 

# 5. FAQ Guide

* Check on Service, type ```sudo systemctl status PTStrakt``` (as shown below)

<p align="center">
<a href="https://github.com/PTS-Team/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/PTStrakt-service2.png" width="600"/>
</p>

* Want to advance edit the file? A user can, but DO NOT redeploy! Just follow the current steps

  1. ```sudo systemctl stop PTStrakt```
  1. ```nano /opt/appdata/PTStrakt/config.json```
  1. ```sudo systemctl start PTStrakt```


