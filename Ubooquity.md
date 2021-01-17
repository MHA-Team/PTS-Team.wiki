_**Table of Contents**_

1. [Intro](#1-intro)
2. [Summary](#2-summary)

----
# 1. Intro

Ubooquity is a free home server for your comics and ebooks library. It supports many types of files, with a preference for ePUB, CBZ, CBR and PDF files. Metadata from library management software Calibre and ComicRack are also supported.

WIKI UNDER CONSTRUCTION - PLEASE CLICK THE LINK BELOW FOR THE OLDER WIKI


# 2. Summary

In the newest deployment the container is missing the port mapping for port 2203. In Portainer you will need to stop the container > click duplicate/edit > click map additional port > 0.0.0.0:2203 to 2203.

In order to create a password you will need to access http://yourip:2203/ubooquity/admin.

Please note - the trailing / will cause an error of being unable to set a password.

Behavior occurs: http://yourip:2203/ubooquity/admin/

Works as normal: http://yourip:2203/ubooquity/admin

