
_**Table of Contents**_

1. [Intro](#1-intro)
2. [Specified Features](#2-specified-features)
3. [How to install](#3-how-to-install)
1. [JDownloader2 with Google OAuth](#i-jdownloader2-with-google-oauth)
1. [JDownloader2 with User Pass](#ii-jdownloader2-with-user-pass)
4. [How to Use](#4-how-to-Use)

__________________________________________________________________________________________________________

# 1. Intro

JDownloader is a download manager, written in Java, which allows automatic download of groups of files from one-click hosting sites. JDownloader supports the use of premium accounts. Some parts, but not all, of JDownloader are open-source. In December 2009 the program's website was in the top 1000 visited websites of Spain. The German online magazine, Chip.de designated it "newcomer of the year" in 2009, after it ranked among the top 50 most downloaded applications, with over half a million downloads in a year.


----------------------------------------------------------------------------


# 2. Specified Features

* Versions run under (Microsoft Windows, Linux, Mac, etc.), and Java 1.5 or higher
* Can download several files simultaneously, over several connections
* Can automatically solve some CAPTCHAs with its own OCR module (JAntiCaptcha)
* Automatic extractor (including password list search) for RAR archives
* Decrypt RSDF, CCF and DLC Container files
* About 300 decrypt plugins for many services. For example, sj.org, UCMS, WordPress, and RLSLog.
* Supports "hoster plugins" for downloading from e.g. a specific one-click hoster (1230 as of 2014)[9]
* Can automatically acquire a new IP address to save waiting time with hosts which limit downloads to one address (1400 routers supported)
* Integrated package manager for additional modules (e.g., Web interface, Shutdown)
* Theme support
* Multilingual

The user-specified download links are split into packages to enable individual pausing and continuing of downloads. The program can be configured to unpack split RAR archives automatically after all parts have been downloaded.

JDownloader supports "waiting time" and CAPTCHA recognition on many file hosting sites, enabling batch downloads without user input. Premium users of one-click-host sites can use multiple connections per downloaded file, which increases download speed in most cases. It also supports Metalink, a format for listing multiple mirrors. Software updates and minor patches are released frequently; by default, JDownloader updates itself upon initialization. As of 2014 JDownloader uses a continuous deployment system where modifications to the program code (e.g. adopting a plugin to changes in a download site's HTTP API) can be released within minutes. For the beta version, frequently occurring errors in plugins are detected via automated error reports (leaving out some privacy-sensitive data including the user's IP address and the name of the downloaded file).

-----------------------------------------------------------------------------------------------------------

# 3. How to install

-------------

# i  JDownloader2 with Google OAuth 

That's the way to install Jdownloader2 on your PTSServer with Traefik and Google OAuth

1 . ``` plexguide ```

2 . ``` [5] Box Apps: Community ```

3 . ``` [1] Utilize Community Box - PlexGuide's ```

4 . ``` jdownloader2 ```

5 . ``` deploy ```



Just wait a little bit 



-----------------------------------------------------------------------------------------------------------

# ii  JDownloader2 with User Pass

That's the way to install Jdownloader2 on your PTSServer with Traefik and User Pass

Default username plex and password guide

1 . Go to the ```/opt/mycontainers``` directory ( ```cd /opt/mycontainers/communityapps/apps```)

2 . Type the command: ``` git init ```

3 . Type the command: ``` git remote add jdownloader2 https://github.com/timekills/jdownloader2-for-plexguide.git ```

4 . Type the command: ``` git pull jdownloader2 timekills-userpass ```

5 . (Optional) ``` rm -r README.md ``` if you don't want the README file cluttering up your directory

------

6 . ``` plexguide ```

7 . ``` [5] Box Apps: Community ```

8 . ``` [1] Utilize Community Box - PlexGuide's ```

9 . ``` jdownloader2 ```

10 . ``` deploy```



Just wait a little bit 

Optionals  

If you want to change the username/password from default plex/guide

1 .) 
go to --> http://www.htaccesstools.com/htpasswd-generator/ and create username/password pair. 
It will give you the plaintext username and hashed password

(example username test and password test will give you test:$apr1$n22fgswn$4Wu4q/Dzc7ACcgiLaoU5d/)


2 .) Edit the /opt/mycontainers/communityapps/apps/jdownloader2.yml file 

(eg. ``` sudo nano /opt/mycontainers/communityapps/apps/jdownloader2.yml ``` )

3 .) 
Replace the line traefik.frontend.auth.basic: plex:$apr1$tosnCNtX$XKXnDaIiW7f0y1nwmd.KL0"
with 
``` traefik.frontend.auth.basic: "yourNewUsername:YourNewHashedPassword." ```

Example =  ``` traefik.frontend.auth.basic: "test:$apr1$n22fgswn$4Wu4q/Dzc7ACcgiLaoU5d/" ```


Go to step 6 back and re-deploy


-----------------------------------------------

# 4. How to Use 




If you this like this; Follow as :+1: 

_Visit our Website By Click the Picture Below!_
(https://PTS)

[![N|Solid](https://camo.githubusercontent.com/348b82630f4f5be3c775c9caed3bb5765b0b3018/687474703a2f2f692e696d6775722e636f6d2f785370773438322e706e67)](https://PTS/forums/PTS-scripting.94/) [![N|Solid](https://camo.githubusercontent.com/653f9f8e115242dddb8f6282d17c8ef550844294/687474703a2f2f692e696d6775722e636f6d2f6d464f304f75582e706e67)](https://PTS/forums/development.14/)
