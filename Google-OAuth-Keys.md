

_**Table of Contents**_

1. [Intro](#1-intro)
1. [PTS YouTube: Google OAuth Key Generation](#2-PTS-youtube-google-oauth-key-generation)
1. [G-Suite Signup](#3-signup-for-google-g-suite-for-business)
1. [Enable the Google Drive API](#4-enabling-the-google-drive-api)
1. [Creating the Google OAuth Keys](#5-creating-the-google-oauth-keys)
1. [Summary](#6-summary)

----
# 1. Intro

Creating your own Google OAuth Key's for RClone is quite easy to do. Originally, PTS required you to create your own keys. Later on, it was discovered you did not have to create them and everything would work fine (you were using rclone's keys). In September 2018, RClone announced that Google rated limited their speeds due to overuse of their own keys. What does that mean for you? Failing to create your own keys will result in PTS Drives or PlexDrive operating at 25% of it's speed potential. Just follow the instruction in creating the keys and you will be good to go!

**NOTE:** These are not the same keys generated or used by PTS Blitz!

# 2. PTS YouTube: Google OAuth Key Generation

Attached is a YouTube that is optional to watch to make the experience much easier for you to understand.  If you have the time, please comment; like the video and subscribe to the PlexGuide series today.

# 3. Signup for Google G-Suite for Business

Prior to starting the process, [**Click Here**](https://goo.gl/7NR3Da) to sign up for GSuite Business Edition; which is required for the entire process to work!

# 4. Enabling the Google Drive API

<p align="center">
<a href="https://console.developers.google.com/apis/library/drive.googleapis.com"><img src="https://plexguide.com/news/wp-content/uploads/2018/10/Xnip2018-10-11_20-21-34-768x258.png" width="400"/></p>

[**CLICK HERE**](https://console.developers.google.com/apis/library/drive.googleapis.com) to directly visit the Google Drive API Page
* Ensure that your logged on as the correct google user and select the correct project!
* Click ENABLE as shown above!

# 5. Creating the Google OAuth Keys

<p align="center">
<a href="#"><img src="https://plexguide.com/news/wp-content/uploads/2018/10/Xnip2018-10-11_20-27-26-300x241.png" width="300"/></p>

[**CLICK HERE**](https://console.developers.google.com/apis/credentials) to navigate to the Google API
* Ensure that your logged on as the correct google user and select the correct project!
* You’ll notice to the left that you’ll see credentials and must be on this area

<p align="center">
<a href="#"><img src="https://plexguide.com/news/wp-content/uploads/2018/10/Xnip2018-10-11_20-29-51-768x519.png" width="600"/></p>
<p align="center"><b>Follow the Picture Guide – OAuth Client ID</b></p>

<p align="center">
<a href="#"><img src="https://plexguide.com/news/wp-content/uploads/2018/10/Xnip2018-10-11_20-34-25-768x389.png" width="600"/></p>
<p align="center"><b>Create an [ Other ] OAuth 2.0 API</b></p>

<p align="center">
<a href="#"><img src="https://plexguide.com/news/wp-content/uploads/2018/10/Xnip2018-10-11_20-37-32.png"/></p>
<p align="center"><b>Your Client ID & Secret for RClone</b></p>

* Store Your Information
* You can always visit the page to retrieve your information
* You will only use this on RClone when creating your gdrive and/or tdrive

# 6. Summary

After enabling the API and following the mentioned tasks, you should have now created your own keys! Utilizing your own keys will speeds up PTSdrive significantly!


