<p align="center"><img src="images/icon.png" width="112" alt="Copperlight icon"></p>
<h1 align="center">Copperlight: Native Minecraft Server Hoster</h1>
<p align="center">Run Java and Bedrock servers on your own Windows PC. A real Windows app, with no website and nothing to install.</p>
<p align="center"><b><a href="https://github.com/BastavX/Copperlight-Minecraft-Server-Hoster/releases/latest/download/Copperlight.exe">Download for Windows</a></b> &nbsp;·&nbsp; <b><a href="https://github.com/BastavX/Copperlight-Minecraft-Server-Hoster/releases/latest/download/Copperlight.apk">Download for Android</a></b> &nbsp;·&nbsp; <a href="GUIDE.md">Guide</a> &nbsp;·&nbsp; <a href="https://github.com/BastavX/Copperlight-Minecraft-Server-Hoster/issues">Report a problem</a></p>

![A server's page](images/server.png)

## What it does
- **Every kind of server:** Vanilla, Paper, Fabric, Forge, Quilt, NeoForge and Bedrock, in old and new versions.
- **Easy start:** pick a preset and press Create. The app downloads the server and Java for you.
- **Mods, plugins and modpacks:** search and install them inside the app.
- **Backups and files:** automatic backups, and a file manager with a text editor.
- **Friends:** a free address that works without touching your router, your own domain, crossplay for Bedrock players, a way to hand the whole server to somebody else, and hosting together, so any friend can start the same world.
- **See what happens:** players and their inventories, a live map, a lag finder and an uptime page.
- **Android app:** control your servers from your phone, get a message when one starts or crashes, or host a small server on the phone itself.
- **Guides inside the app:** every feature explained step by step.
- **Saves power:** empty servers sleep and wake up when someone joins.

| All your servers | A new server |
|---|---|
| ![Status page](images/status.png) | ![New server page](images/new-server.png) |

## Discord messages with pictures
Paste a webhook link and the app posts when the server starts, stops, sleeps or crashes, and shows who is playing. No bot needed.

![Online card](images/discord-online.png)
![Players card](images/discord-players.png)

## Install
1. Download [Copperlight.exe](https://github.com/BastavX/Copperlight-Minecraft-Server-Hoster/releases/latest/download/Copperlight.exe) and put it in a folder of its own.
2. Open it. There is nothing to install.
3. Windows may say it doesn't know the app, because the file isn't signed. Only continue if you downloaded it from this page: press **More info**, then **Run anyway**.

You need 64-bit Windows 10 or 11 and enough free memory for the server, about 2 to 4 GB for a small one.

Read [the guide](GUIDE.md) before you invite friends.

## The Android app
![The Android app](images/phone.png)

1. On your phone, download [Copperlight.apk](https://github.com/BastavX/Copperlight-Minecraft-Server-Hoster/releases/latest/download/Copperlight.apk) and open it. Android asks if you allow apps from your browser, because this one isn't in the Play Store.
2. On your PC, open Copperlight, press **Phone** and make a code. Type it into the app.

**Hosting on the phone** needs Android 8 or newer, a 64-bit phone and ideally 6 GB of memory or more. It suits 2 to 4 friends. Java players can join from anywhere with a free address. Bedrock players have to be on the same Wi-Fi.

At home the app talks to your PC directly. Away from home, messages go through the public service [ntfy.sh](https://ntfy.sh), encrypted with your code.

The app uses Java for Android from the [Termux](https://termux.dev) project, [Paper](https://papermc.io), [Geyser and Floodgate](https://geysermc.org) and [playit](https://playit.gg), which it downloads when you need them. It contains [libdatachannel-java](https://github.com/opencollab-incubator/libdatachannel-java) and [libdatachannel](https://github.com/opencollab-incubator/libdatachannel) (MPL 2.0, unchanged source at those links), [OpenSSL](https://www.openssl.org) (Apache 2.0) and [XZ for Java](https://tukaani.org/xz/java.html) (public domain).

## Contributors
- [BastavX](https://github.com/BastavX): idea, design choices and testing
- [Claude](https://claude.com), an AI by Anthropic: code, pictures and guide

## Terms
Copperlight is free to use, but it is not open source and its source code isn't published here. See [LICENSE.txt](LICENSE.txt).

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
