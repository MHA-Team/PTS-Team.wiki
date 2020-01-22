
_**Table of Contents**_

1. [Intro](#1-Teamspeak-371-Server-on-Alpine)
1. [Access Information](#2-access-information)
1. [Configuration Information](#3-configuration-information)
1. [Summary](#4-summary)

----
# 1. Teamspeak 3.7.1 Server on Alpine

21MB docker container running a Teamspeak 3.7.1 server

| Image size | RAM usage | CPU usage |
| --- | --- | --- |
| 21.3MB | 15MB | Low |

It is based on:

- [Alpine 3.9](https://alpinelinux.org)
- [libstdc++](https://pkgs.alpinelinux.org/package/3.9/main/x86_64/libstdc++)
- [CA-Certificates](https://pkgs.alpinelinux.org/package/3.9/main/x86_64/ca-certificates)
- [Teamspeak 3.7.1 alpine](https://www.teamspeak.com/en/downloads.html#server)

## Features

- Low size of **21.3MB**
- Regular healthcheck
- Runs without root
- Minimalist (trimmed out mariadb option)


# 2. Access Information

Protocol | Address | Notes
--- | --- | ---
traefik** | teamspeak3:9987 | Only for [[Internal App-to-App Communication]] 
https | teamspeak3.domain.com | [[Traefik]] must be Deployed; Remote Servers
http | domain.com:9987 | Poor Security Practice - Stop with [[PTS Port Guard]]
http | ipv4:9987 | Ideal Only for Local Servers

** Ideal for Apps to communicate between with one another. [[Click Here|Internal App-to-App Communication]] for more info!

 - The UDP port 9987 is used for the main voice server
    - The TCP port 10011 is used for file transfers
    - The TCP port 30033 is used for remote management

# 3. Configuration Information
**NOTE:** Starting with v8.1, plexguide will autoconfigure the paths, categories, and some essential settings by default.

## First-time setup
Download a client on your machine from [https://www.teamspeak.com/downloads.html#client](https://www.teamspeak.com/downloads.html#client)
1. Install it and launch it
1. On your Teamspeak desktop client, enter teamspeak3.domain.com to connect.
1. On your Docker host, enter the following:

    ```bash
    docker logs teamspeak
    ```

    You should see a few lines similar to:

    ```sh
    2018-04-16 02:54:18.228719|WARNING |VirtualServer |1  |--------------------------------------------------------
    2018-04-16 02:54:18.228789|WARNING |VirtualServer |1  |ServerAdmin privilege key created, please use the line below
    2018-04-16 02:54:18.228825|WARNING |VirtualServer |1  |token=u3bJyR+ZcUJRxgJ+CKsJmQgygR+gMuPMz7qkyaQa
    2018-04-16 02:54:18.228855|WARNING |VirtualServer |1  |--------------------------------------------------------
    ```

    Copy the token `u3bJyR+ZcUJRxgJ+CKsJmQgygR+gMuPMz7qkyaQa` to identify as the administrator using the Teamspeak client.

1. In your Teamspeak client, follow the instructions as shown on the following pictures:

    ![Client step 1](https://github.com/qdm12/teamspeak-server-alpine/blob/master/readme/client1.png?raw=true)

    ![Client step 2](https://github.com/qdm12/teamspeak-server-alpine/blob/master/readme/client2.png?raw=true)

    Enter the Docker host LAN IP address as well as your admin token you previously copied.

    ![Client step 3](https://github.com/qdm12/teamspeak-server-alpine/blob/master/readme/client3.png?raw=true)

    You are now connected as administrator to your Teamspeak server

    ![Client step 4](https://github.com/qdm12/teamspeak-server-alpine/blob/master/readme/client4.png?raw=true)

    You might want now to:
    - Set encrypted voice communication globally on (right click on server -> Edit virtual server -> Security tab -> Channel voice encryption (bottom) )
    - Set a password
    - Set permissions
    - Set up and modify channels

## Default Paths (configured automatically)

Path | Info | Docker Mountpoint 
--- | --- | ---
Data Folder | /opt/appdata/teamspeak3/data | /data
Logs Folder | /opt/appdata/teamspeak3/logs | /logs

 - The `data` directory contains the database `ts3server.sqlitedb`, and IP blacklist and whitelist `query_ip_blacklist.txt` and `query_ip_whitelist.txt`
    - The `logs` directory contains text log files

# 4. Summary

To share your Teamspeak server with other people, give them your public IP address or domain name, and the password to access the server if applicable.

