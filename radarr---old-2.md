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

<img src="https://raw.githubusercontent.com/Admin9705/PlexGuide.com-The-Awesome-Plex-Server/Version-5/scripts/plexguide-logo5.PNG" alt="PlexGuide.com Logo"/>
</p>

## Initial Start
* Visit Radarr @ http://ipv4address:7878
* Click Settings in the Upper Right Corner

<p align="center">
  <img src="https://image.ibb.co/hijxHm/Snip20171125_9.png?raw=true" alt="Radarr Settings - PlexGuide.com"/>
</p>

* Turn ON Advanced Settings in the Upper Right Corner
* Click Save

<p align="center">
  <img src="https://image.ibb.co/eQ3MA6/Snip20171125_10.png" alt="Radarr Advanced - PlexGuide.com"/>
</p>

## Media Management Tab

<p align="center">
  <img src="https://image.ibb.co/mb403R/Snip20171125_12.png" alt="Radarr Media Management - PlexGuide.com"/>
</p>

1. Rename Movies - Yes
2. Analyze Video Files - No
3. Click Save in the Upper Right Corner

## Profiles Tab & Quality Tabs

<p align="center">
  <img src="https://image.ibb.co/iLpdq6/Snip20171125_13.png" alt="Radarr Profile Quality - PlexGuide.com"/>
</p>

- Profiles
  - Recommend to keep the [Any] Profile
  - Make your adjusts for the [Any] Profile

- Adjust Quality
  - Not adjusting the max may result in downloading 15GB files
  - Not adjusting the minimum size may result in 300MB 1080P files

## Indexers Tab

<p align="center">
  <img src="https://image.ibb.co/hBFjV6/Snip20171125_14.png" alt="Radarr Indexers - PlexGuide.com"/>
</p>

1. Require at least one NZB Indexer
2. The drop downlist provided by the NEWZNAB are good ones to utilize

Optional
To disable download of 3D movie files.

1. Restrictions: Must not contain, 3D, 3d,SBS,sbs.
<img src="http://image.ibb.co/dnNr7w/Screen_Shot_2017_12_06_at_10_38_52.png" alt="disable 3d"/>

## Download Client Tab

1. Select SABNZBD and turn this one on
2. Name: SABNZBD
3. Host: Domain or IPv4 Address (do not use localhost)
4. Port: 8090
5. API Key: Visit SABNZBD @ http://your-address:8090/sabnzbd/config/general/ and retrieve the API key
6. Username: If you created one in SABNZBD, put it here; otherwise leave blank
7. Password: If you created one in SABNZBD, put it here; otherwise leave blank
8. Category: Movies
9. Recent Priority: High
10. Older Priority: Normal or Low

## General Tab:
  - Security:
  - Authentication: Forms (Login Page)
  - Username: remember it
  - Password: remember it
  - Automatic: On
  - [Click] save changes at top right

## Movies Icon: [Click] at the top
  - [Click] + Add Movies
  - [Click] Bulk Import Movies (can take awhile) (only applies if you have stuff on your G-Drive)
  - [Location] If existing on disk, should be /unionfs/movies/
  - [Click] and then scroll down and click the [OK]
  - Let it load, can take awhile if you have many, if not; proceed
  - Once loaded, click the green check.  After this, you're good in setting your movie location (where they currently are)

## Finished

Now visit http://your-address:7878 and enjoy!
