_**Table of Contents**_

1. [Intro](#1-intro)
1. [Setting Up Portainer](#2-setting-up-portainer)
1. [Locked out of Portainer?](#3-locked-out-of-portainer?)
1. [Application Access](#4-application-access)
1. [Summary](#5-summary)

----

## . Intro

Portainer is a program that helps you manage your docker containers. If you want to delete , stop, or restart a docker container; you can easily do so with the portainer user interface (rather than going SSH and typing all kinds of commands). You can adjust containers settings, manage resource, and manage from within inside the container to gain perspective. 

Just think of Portainer as the GUI version to manage your containers compared to using CMD Line; while having powerful functions such as replication or amending containers on the go!



## 2. Setting Up Portainer

* Visit http://ipv4:9000 
* Select [Local]
* That's It!

## 3. Locked Out Portainer?

It's not the end of the world.  To resolve the problem, use [[PTS Box's|PTS Box]] uninstaller to remove the program and then reinstall.

## 4. Application Access

Protocol | Address | Notes
--- | --- | ---
traefik** | portainer:9000 | Only for [[Internal App-to-App Communication]] 
https | portainer.domain.com | [[Traefik]] must be Deployed; Remote Servers
http | domain.com:9000 | Poor Security Practice - Stop with [[PTS Port Guard]]
http | ipv4:9000 | Ideal Only for Local Servers

** Ideal for Apps to communicate between with one another. [[Click Here|Internal App-to-App Communication]] for more info!

## 5. Summary

Portainer is one of the most heavily used docker applications that you will utilize overtime. It's great for management, troubleshooting, and also has the ability to provide a perspective on how your docker container is able to see the server!


