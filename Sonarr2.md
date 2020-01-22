
<p align="center">
<a href="https://github.com/PTS-Team/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/preview-radarr.png" width="500"/>
</p>

Quick Reference - [http://radarr.PTS](http://radarr.PTS)

_**Table of Contents**_

1. [Intro](#1-intro)
1. [Access Information](#2-access-information)
1. [PTS YouTube](#3-PTS-youtube)
1. [General Configuration](#4-general-configuration)
   1. [A. Media Management](#a-media-management)
   1. [B. Folder Management / Importing](#b-folder-management--importing)
   1. [C. File Management](#c-file-management)
1. [Configuration /w NewsGroups](#5-configuration---newsgroups)
   1. [A. General Information](#a-general-information)
      1. [i. Adding Indexers - No NZBHydra](#i-adding-indexers---no-nzbhydra-usage)
      1. [i. Adding Indexers - /w NZBHydra](#ii-adding-indexers---w-nzbhydra)
   1. [A. Setting up the Downloader](#b-setting-up-a-downloader)
1. [Configuration /w Torrents](#6-configuration---torrents)
1. [Summary](#7-summary)

----
# 1. Intro

Radarr is one of the most recognized programs utilized in order to obtain, maintain, and uPTSrade a user's movie quality content. Radarr operates in a hasty and efficient manner and provides a high degree of confidence in organizing and renaming files to be recongized both by [[Plex]] & [[Emby]]. For [[USENet|Usenet or BitTorrent]], Radarr works both with [[NZBGET]] & [[SABNZBD]].

<p align="center">
<a href="https://github.com/PTS-Team/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/logo-radarr.png" width="150"/>
</p>

Radarr is a PVR for [[USENet|Usenet or BitTorrent]] and [[BitTorrent|Usenet or BitTorrent]] users. It can monitor multiple RSS feeds for new movies and will grab, sort and rename them. It can also be configured to automatically uPTSrade the quality of files already downloaded when a better quality format becomes available.

# 2. Access Information

## a. General Access

Protocol | Address | Notes
--- | --- | ---
traefik** | radarr:7878 | Only for [[Internal App-to-App Communication]]
https | radarr.domain.com | [[Traefik]] must be Deployed; Remote Servers
http | domain.com:7878 | Poor Security Practice - Stop with [[PTS Port Guard]]
http | ipv4:7878 | Ideal Only for Local Servers

** Ideal for Apps to communicate between with one another. [[Click Here|Internal App-to-App Communication]] for more info!

## b. Library Access

Generally, the default path should be ```/mnt/unionfs/movies``` for adding movies!

# 3. PTS YouTube

<p align="center">
<a href="https://youtu.be/7RXMKQeQbqM" target="_blank"><img src="https://PGBlitz.com//wikipics/youtube-radarr.png" width="600"/>
</p>

# 4. General Configuration

Start off by ensuring that the advanced view is turned on and is on when making any changes! Certain things will be hidden if you fail to do so!

<p align="center">
<a href="https://github.com/PTS-Team/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/radarr-advanced.png" width="300"/>
</p>

Generally, the following actions must be taken for both USENET and Torrents. Select settings as highlighted below.

<p align="center">
<a href="https://github.com/PTS-Team/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/radarr27.png" width="600"/>
</p>

Next, select media management. From here, scroll down until you see Episode Naming. Make sure to turn that on. If not, file names will be stored as is and may complicate the setup with [[Plex]] and/or [[Emby]]

## A. Media Management

1. Rename Movies: Yes
2. Colon Replacement Format: Yes
3. Standard Move Format: Optional - Copy & Paste Below

```{Movie Title} ({Release Year}) [{MediaInfo VideoCodec}-{Quality Title} {MediaInfo Audio-}{MediaInfo AudioChannels}]```

<p align="center">
<a href="https://github.com/PTS-Team/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/radarr1.png" width="600"/>
</p>

## B. Folder Management / Importing

1. Skip Free Space Check: Enable

<p align="center">
<a href="https://github.com/PTS-Team/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/radarr2.png" width="400"/>
</p>

## C. File Management

Next, scroll down to file management and [TURN OFF] analyse video files. If left on, it will ring up the API usage for G-Suite and result in slower scans being conducted by Radarr.

<p align="center">
<a href="https://github.com/PTS-Team/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/radarr3.png" width="400"/>
</p>

After making the following changes, it's recommend to save the changes before moving on to anything else.

# 5. Configuration - NewsGroups

NOTE: Ensure that you followed the steps in [Step 4 - General Configuration First](https://github.com/PTS-Team/PTS-Team/wiki/Radarr#4-general-configuration)

## a. General Information

Note that you setup your indexers in two ways. A user can post their indexers here directly, or setup [[NZBHydra]] which will sort and attempt to utlize the best nzb to download user connect. [[NZBHydra]] is completely optional.

News Group indexer information is generally easy to setup. The great thing about Radarr is that there is prebuilt list of indexers to select from (meaning you do not have to discover them on your own). Select the [+] symbol in order to add an indexer.

<p align="center">
<a href="https://github.com/PTS-Team/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/radarr4.png" width="600"/>
</p>

### i. Adding Indexers - No NZBHydra Usage

Next, you will see custom and presets. Custom should only be selected if the indexer that's being utilized is not on the preset list. If on the preset list, select it.

<p align="center">
<a href="https://github.com/PTS-Team/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/radarr6.png" width="300"/>
</p>

After selecting the indexer, the only thing that has to be done is add the API Key. Indexers provide API keys outright or buried within the settings of their website. Ensure that the key is not known or shared to others. Some indexers may ban the use of your key if excessive IP address are detected.

Warning: NZBGeek even though advertising unlimited usage; they truly are not. If utilizing PlexGuide to search 100's of items daily, NZBGeek will accuse you of scrapping their website. You have been warned!

<p align="center">
<a href="https://github.com/PTS-Team/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/radarr7.png" width="300"/>
</p>

Once done, conduct a test to ensure that the Indexer is working. Click save and repeat again if required.

### ii. Adding Indexers - /w NZBHydra

Before proceeding onward, you must have [[NZBHydra]] deployed with at least one working indexer configured. Failing to had have an indexer setup will result in being unable to connect to NZBHydra.

To Setup, goto the Indexers Tab and click the [Custom] button!

<p align="center">
<a href="https://github.com/PTS-Team/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/radarr8.png" width="300"/>
</p>

Next, setup the following:

1. Name: Anything You Want (NZBHydra Recommended)
2. URL: ```http://nzbhydra:5076```
3. API: Obtained from [[NZBHydra]]

<p align="center">
<a href="https://github.com/PTS-Team/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/radarr11.png" width="400"/>
</p>

When Finished, select [Save] in the upper right corner.

## b. Setting Up a Downloader

### i. General Information

It is recommend to have [[NZBGET]] or [[SABNZBD]] deployed before moving on to ensure that connection is working when teseting. First, start by selecting download clients and then selecting the [+] symbol. For Google GCE, it is recommended to use [[NZBGET]] due to it's ability to keep up with mass downloads!

<p align="center">
<a href="https://github.com/PTS-Team/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/radarr12.png" width="500"/>
</p>

You only have two choices primarily to choose from. Select either [[NZBGET]] or [[SABNZBD]] and then follow the instructions below based on your choice.

<p align="center">
<a href="https://github.com/PTS-Team/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/radarr13.png" width="250"/>
</p>

#### (1). Setting up NZBGET

Prior to setting up, ensurue to have [[NZBGET]] deployed first!

1. Type in the Name ```nzbget```
2. For host, type in ```nzbget``` (not localhost or the ip address)
3. Ensure that port is ```6789```
4. Put the username and password of NZBGET (if one was set)
5. Must be ```movies``` (all lowercase)
6. Test the connection
7. Select [Save]

<p align="center">
<a href="https://github.com/PTS-Team/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/radarr15.png" width="600"/>
</p>

Once complete, exit!

#### (2). Setting up SABNZBD

Prior to setting up, ensurue to have [[SABNZBD]] deployed first!

1. Type in the Name ```sabnzbd```
2. For host, type in ```sabnzbd``` (not localhost or the ip address)
3. Ensure that port is ```8080```
4. Paste your API key from SABNZBD
5. Put the username and password of NZBGET (if one was set)
6. Must be ```movies``` (all lowercase)
7. Test the connection
8. Select [Save]

<p align="center">
<a href="https://github.com/PTS-Team/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/radarr16.png" width="600"/>
</p>

Once complete, exit!

### iv. Downloader settings

#### (1). Advanced Settings

Ensure that advanced settings are turned on.  You will fail to see the remote mappings if you fail to do so!

<p align="center">
<a href="https://github.com/PTS-Team/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/radarr-advanced.png" width="300"/>
</p>

#### (2). Completed & Failed Download Handling

By default, nothing has to change as shown in the picture below.  The remove options are optional; if you wish to change them.

<p align="center">
<a href="https://github.com/PTS-Team/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/radarr17.png" width="400"/>
</p>

#### (3). Remote Path Mappings

This step is highly encourage to complete. [Click Here](https://github.com/PTS-Team/PTS-Team/wiki/Remote-Path-Mappings#3-setting-up-via-radarr) for instructions! Failing to do so will require your files being downloaded and reuploaded for any file name changes!

### v. Connect to Plex to AutoScan

[[Plex]] should be deployed before you set this portion up; so a test can be conducted! [Click Here](https://github.com/PTS-Team/PTS-Team/wiki/Plex-to-AutoScan#3-setting-up-via-radarr) on for information on how to setup via Radarr.

### vi. Recommended NewsGroups

Top 5 tier news-server recommended by PlexGuide for [[SABNZBD]] & [[NZBGET]]! Very well known for completion and speeds (and my actual personal use):

1. [NewsHosting](https://www.newshosting.com/partners/?a_aid=5a65169240efd&a_bid=5ecfe99b)
2. [UseNetServer](www.usenetserver.com/partners?a_aid=5a65169240efd&a_bid=5725b6ed)
3. [EasyNews](http://www.easynews.com/?a_aid=5a65169240efd&a_bid=ef2f9ea1)
4. [Pure USENet](http://www.pureusenet.nl/?a_aid=5a65169240efd&a_bid=319a7543)
5. [XLNED](http://www.xlned.com/?a_aid=5a65169240efd&a_bid=01dbc987)

# 6. Configuration - Torrents

NOTE: Ensure that you followed the steps in [Step 4 - General Configuration First](https://github.com/PTS-Team/PTS-Team/wiki/Radarr#4-general-configuration)

## Setting up Jackett | Indexers

* Visit the [[Jackett]] Wiki to obtain the URL & API.
* Paste in the URL, but once your done; change the address to match http://jackett:9117 as shown below.
* Paste in your API key
* Select Save

<p align="center">
<a href="https://PGBlitz.com//wikipics/sonarr-jack.png" target="_blank"><img src="https://PGBlitz.com//wikipics/sonarr-jack.png"/>
</p>

## b. Setting Up a Downloader

### i. General Information

It is recommended to have your torrent client deployed prior to configuration!

<p align="center">
<a href="https://github.com/PTS-Team/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/radarr12.png" width="500"/>
</p>

Now select a torrent program as shown below.

<p align="center">
<a href="https://github.com/PTS-Team/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/radarr25.png" width="600"/>
</p>

#### (1). Setting up RuTorrent

Next, enter the following information!

1. Name: Can Be Anything (Recommend ~ Plex)
2. Enable: Yes
3. Host: rutorrent
4. Port: 80
5. Url Path: RPC2
6. Username & Password: Add if one applies
7. Category: tv-radarr
8. Recent Priority: High | Older Priority: Normal

<p align="center">
<a href="https://github.com/PTS-Team/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/radarr22.png" width="600"/>
</p>

Once complete, exit!

### iv. Downloader Settings

#### (1). Advanced Settings

Ensure that advanced settings are turned on.  You will fail to see the remote mappings if you fail to do so!

<p align="center">
<a href="https://github.com/PTS-Team/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/radarr-advanced.png" width="300"/>
</p>

#### (2). Completed & Failed Download Handling

By default, nothing has to change as shown in the picture below.  The remove options are optional; if you wish to change them.

<p align="center">
<a href="https://github.com/PTS-Team/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/radarr17.png" width="400"/>
</p>

#### (3). Remote Path Mappings

This step is required. [Click Here](https://github.com/PTS-Team/PTS-Team/wiki/Remote-Path-Mappings#3-setting-up-via-radarr) for instructions! Failing to do so will result in things not uploading.

### v. Connect to Plex to AutoScan

[[Plex]] should be deployed before you set this portion up; so a test can be conducted. [Click Here](https://github.com/PTS-Team/PTS-Team/wiki/Plex-to-AutoScan#3-setting-up-via-radarr) on for information on how to setup via Radarr.

Test it and then Save! That's it!

# 7. Summary

Radarr is a very easy program to utilize.  As long as you follow the basic information, any user just be good to go.  If you have any questions, please visit our forums at https://PTS


