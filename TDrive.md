
_**Table of Contents**_

1. [Intro](#1-intro)
2. [Special Commands](#2-special-commands)
3. [PTS Clone Notice](#3-PTS-clone-notice)
4. [Manual Configuration](#4-manual-configuration)
4. [Summary](#5-summary)

----
# 1. Intro

Main points about using tdrive:

* tdrive serves as a large storage point using rotational user accounts to store your data
* gdrive is mandatory even if only using team drives (tdrive)

By default, you can utilize rclone without using your own keys. As of October 2018, it has been reported that Google has rated limited rclones' default keys due to over extensive use. You must generate and utilize your own [[Google OAuth Keys]]!

# 2. Special Commands

* Typing `sudo tdrive` & pressing <kbd class="platform-all">ENTER</kbd> shows you the tdrive status.
* Typing `sudo tdrive` & pressing <kbd class="platform-all">ENTER</kbd> shows you the tdrive mount code.
* Typing `sudo systemctl restart tdrive` & pressing <kbd class="platform-all">ENTER</kbd> shows you the tdrive status.

# 3. PTS Clone Notice

As of PTS 7.4, PTS takes care of the `tdrive` for the user! No more manual editing, but we will keep the manual instructions below. [[PTS Clone]] makes it that simple. Just have your [[Google OAuth Keys]] ready, select gdrive, deploy, and that's it!

<p align="center">
<a href="https://github.com/PTS-Team/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/PTS-clone-gdrive.png" width="600"/>
</p>

# 4. Manual Configuration

RClone as of 1.44

**START:**
Type <kbd class="platform-all">n</kbd> & Press <kbd class="platform-all">ENTER</kbd>

**NAME:** Type ```tdrive``` & press <kbd class="platform-all">ENTER</kbd>

**STORAGE:** Type ```drive``` & press <kbd class="platform-all">ENTER</kbd>

**CLIENT ID:**
* Failure to create one results in your drive operating at 10% speeds!
* [[Click Here|Google OAuth Keys]] for instructions on how to generate one!

**CLIENT ID:**
* Failure to create one results in your drive operating at 10% speeds!
* [[Click Here|Google OAuth Keys]] for instructions on how to generate one!

**SCOPE:** Ignore & press <kbd class="platform-all">ENTER</kbd>

**ROOT_FOLDER_ID**: Ignore & press <kbd class="platform-all">ENTER</kbd>

**SERVICE_ACCOUNT_FILE**: Ignore & press <kbd class="platform-all">ENTER</kbd>

**EDIT ADVANCED CONFIG**: Type `n` & press <kbd class="platform-all">ENTER</kbd>

----------------------------

<p align="center">
<a href="https://github.com/PTS-Team/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/rclone-autoconfig.png" width="600"/>
</p>

----------------------------

**USE AUTO CONFIG?**: Type `n` & press <kbd class="platform-all">ENTER</kbd>

----------------------------

<p align="center">
<a href="https://github.com/PTS-Team/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/rclone-autoconfig.png" width="600"/>
</p>

----------------------------

**ENTER VERIFICATION CODE**: Some Tips Below

* Windows Putty Users: Just highlight the code and then paste into a browser. Do not right click when copying; just highlight. When you copy the response from the browser to the putty terminal window, click the area and then right click.

* Windows Ubuntu Users: There is a copy and paste hidden window if you right click on the top of the tool-bar.

* Everyone Else: Should be good with standard right click, copy & paste with terminal (including MAC users)

----------------------------

<p align="center">
<a href="https://github.com/PTS-Team/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/rclone-googlesnip.png" width="600"/>
</p>

----------------------------

**CONFIGURE THIS AS A TEAMDRIVE**: <kbd class="platform-all">y</kbd> & press <kbd class="platform-all">ENTER</kbd>

**SELECT A TEAMDRIVE**: Select the CORRECT TEAMDRIVE & <kbd class="platform-all">ENTER</kbd>

**IS THIS OK**: <kbd class="platform-all">y</kbd> & press <kbd class="platform-all">ENTER</kbd>

**Main Menu**: <kbd class="platform-all">q</kbd> & press <kbd class="platform-all">ENTER</kbd>

# 5. Summary

So either you conducted action the easy way or the hard way. Regardless, you configured rclone to talk to your Google Drive. PTS has safeguards built in to prevent you from launching an unknown or non-working drive. Good luck!


