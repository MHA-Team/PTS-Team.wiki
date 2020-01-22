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

### Do NOT FORGET SECURITY BASICS 101

<p align="center"><kbd><img src="https://pgblitz.com/media/snip20180506_297-png.141/full"></kbd></p>

----

## Page Table of Contents

In this section, we will discuss the following steps:
* [Root Password](https://github.com/PTS-Team/PTS-Team/wiki/Securing-the-Server#root-password)
* [SUDO user account](https://github.com/PTS-Team/PTS-Team/wiki/Securing-the-Server#sudo-user-account)
* [PlexGuide Install](https://github.com/PTS-Team/PTS-Team/wiki/Securing-the-Server#plexguide-install)
* [Fail2Ban](https://github.com/PTS-Team/PTS-Team/wiki/Securing-the-Server#fail2ban)
* [UFW](https://github.com/PTS-Team/PTS-Team/wiki/Securing-the-Server#ufw)
* [SSH Root Access](https://github.com/PTS-Team/PTS-Team/wiki/Securing-the-Server#ssh-root-access)
* [SSH Key Method - Not done yet!](https://github.com/PTS-Team/PTS-Team/wiki/Securing-the-Server#ssh-key-method)

## Root Password

First thing to do if you were given a **root** password from you **Server/VPS** provider (especially via email) is to change it, please type:-
```sh
passwd
```
_NOTE: My system is a mix of German and English, will update images later to English!_
<p align="center"><kbd><img src="https://pgblitz.com/media/root-password.129/full"></kbd></p>

Type your chosen password twice (don't worry if you do not see the cursor move, it's meant to stay blank for security reasons) and you should see something like this:-

<p align="center"><kbd><img src="https://pgblitz.com/media/root-password-changed.130/full"></kbd></p>

## SUDO user account

Next we want to create a SUDO user account as it's not a good idea to access and run everything with **root**!

_Remember to change **YOUR-USERNAME** to whatever you want_
```sh
useradd -m -d /home/YOUR-USERNAME YOUR-USERNAME
usermod -aG sudo YOUR-USERNAME
```
Here we create a password for your new user (ideally different from your **root** password)
```sh
passwd YOUR-USERNAME
su YOUR-USERNAME
sudo usermod -s /bin/bash YOUR-USERNAME
### Switch to new user home folder ###
cd ~
```
_Example to compare against:-_
<p align="center"><kbd><img src="https://pgblitz.com/media/new-user-account.133/full"></kbd></p>

_To exit out of your new user or ssh you can type ```exit``` and to change user just type ```su YOUR-USERNAME```_

## PlexGuide Install

Now we need to install **PTS** so that **Fail2Ban** and **UFW** are installed automatically.
_**NOTE: This step can be skipped if you have already installed PlexGuide**_

[CLICK HERE](https://PTS/threads/plexguide-install-instructions.243/) for methods and come back after you've installed it using the ```plexguide``` command.


**You're nearly done, 3 more important steps to take!**

## Fail2Ban

[CLICK HERE](https://PTS/threads/fail2ban.422/) to set up the **Fail2Ban Ban Hammer** and come back afterwards.

## UFW

**UFW** is your firewall, we'll just show you the minimum steps needed to protect your Server
```sh
sudo ufw status verbose
sudo ufw default allow outgoing
sudo ufw default deny incoming
```
Make sure to allow ssh or you will not be able to login!
```sh
sudo ufw allow ssh
sudo ufw enable
```
<p align="center"><kbd><img src="https://pgblitz.com/media/ufw.132/full"></kbd></p>

Plenty more info out there if you want to make your server even more secure!

Here are two you can have a read of:-

Reference 1: https://www.cyberciti.biz/faq/howto-configure-setup-firewall-with-ufw-on-ubuntu-linux/

Reference 2: https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-with-ufw-on-ubuntu-14-04

**_Reboot your Server and login using your new user account as we will switch off root access in the next step!_**
```sh
sudo reboot
```

## SSH Root Access

Finally, we should block **root** login via **ssh** as this is what bots tend to hack first!
```sh
sudo nano /etc/ssh/sshd_config
```
Look for ```PermitRootLogin yes``` and change the **yes** to **no** like this:-

<p align="center"><kbd><img src="https://pgblitz.com/media/ssh-root-config.131/full"></kbd></p>

Now to activate it we need to restart the ssh service with:-
```sh
sudo service ssh restart
```

## SSH Key Method


_- Please feel free to complete this for us!_

----
### For further reading check out the following:-

Info on securing servers via this blog:
https://blog.devolutions.net/2017/4/10-steps-to-secure-open-ssh

Digital Ocean advice:
https://www.digitalocean.com/community/tutorials/7-security-measures-to-protect-your-servers

----
_Visit our Website By Click the Picture Below!_
[![N|Demo](https://pgblitz.com/media/PTSdemo-png.16/full)](https://PTS)

[![N|Solid](https://camo.githubusercontent.com/348b82630f4f5be3c775c9caed3bb5765b0b3018/687474703a2f2f692e696d6775722e636f6d2f785370773438322e706e67)](https://PTS/forums/PTS-scripting.94/) [![N|Solid](https://camo.githubusercontent.com/653f9f8e115242dddb8f6282d17c8ef550844294/687474703a2f2f692e696d6775722e636f6d2f6d464f304f75582e706e67)](https://PTS/forums/development.14/)
