

_**Table of Contents**_

1. [Intro](#1-intro)
2. [Access Information](#2-access-information)
3. [Summary](#3-summary)
4. [Set to Private] (#4-set-to-private)
5. [Add Users] (#5-add-users)
----
# 1. Intro

A self-hosted IRC that allows a client to work smoothly on every desktop, smartphone and tablet.  It doesn’t matter what OS you use. The Lounge just works wherever Node.js runs.  It has modern features brought to IRC and Push notifications, link previews, new message markers, and more bring IRC to the 21st century. Always connected.

<p align="center"><kbd><img src="https://user-images.githubusercontent.com/8675906/28143204-53116e8c-6719-11e7-992b-d1ba442c6c37.png"></kbd></p>

Remains connected to IRC servers while you are offline. Cross platform. It doesn’t matter what OS you use, it just works wherever Node.js runs. Responsive interface. The client works smoothly on every desktop, smartphone and tablet. Synchronized experience. Always resume where you left off no matter what device.



# 2. Access Information

To access the program after deployment, you can reach it via the following methods. Subdomain access is only accessible by setting up [[Traefik]].

* https://thelounge.domain.com
* http://domain.com:9100 
* http://ipv4-address:9100

[Click Here](https://thelounge.chat/docs/) to view their wiki!

# 3. Summary

A simple way for a user to deploy an IRC chat!

# 4. Set to Private

change the line where it says public from true to false

nano /opt/appdata/thelounge/config.js

# 5. Add Users

sudo docker exec -it thelounge s6-setuidgid abc thelounge add yourusername
