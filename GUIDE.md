# Copperlight guide

## What to do, and what not to do

### Getting started
**Do**
- ✅ Press New server, pick a preset and press Create server. Then press Start.
- ✅ Join with "localhost" on this PC. On your home Wi-Fi, use the home network address in the Share tab.
- ✅ Use the same Minecraft version, and the same mods, as the server.
- ✅ Leave Copperlight open or in the tray while friends are playing.

**Don't**
- ❌ Don't close the app with the task manager. Quit it from the icon next to the clock, so every world is saved.
- ❌ Don't give one server all of your memory. Windows and your own game need some too.

### Playing with friends
**Do**
- ✅ Press Get a free address in the Share tab before you invite anyone. It works even if your router lets nobody in.
- ✅ Verify your email at playit.gg if you made an account there. Friends may not get in before that.
- ✅ Turn on "Only listed players can join" in the Players tab before you share the address.

**Don't**
- ❌ Don't type a made-up domain or tunnel address. It leads to somebody else's computer and Minecraft says "Connection timed out".
- ❌ Don't post your bare home address (numbers like 203.0.113.7) in public places. A domain or tunnel is safer.
- ❌ Don't leave online-mode off on a server that strangers can reach. Anyone could join using your name.

### Worlds and backups
**Do**
- ✅ Make a backup before you change the version, add many mods or edit files.
- ✅ Copy a backup to another drive or the cloud now and then. A broken drive takes its backups with it.
- ✅ Stop the server before you replace, rename or delete its files.

**Don't**
- ❌ Don't open a world in an older Minecraft version. It can break for good.
- ❌ Don't delete the "world" folder. That is everything you built.
- ❌ Don't turn off the PC while the app says it is saving your worlds.

### Mods and plugins
**Do**
- ✅ Pick mods made for your server's type and Minecraft version.
- ✅ Add a few at a time, so you know which one caused a problem.
- ✅ Send friends the mod pack from the Share tab if the server has mods they need.

**Don't**
- ❌ Don't download mods from sites that copy other people's files. Use the app's search or the maker's own page.
- ❌ Don't mix types: Fabric mods don't work on Forge, and plugins only work on Paper.

### When it feels slow
**Do**
- ✅ Use the lag finder on the Status page while it is slow.
- ✅ Lower the view distance in Settings first. It helps the most.
- ✅ Let empty servers sleep. Joining wakes them.

**Don't**
- ❌ Don't run big games, video exports and several servers at the same time on a small PC.

### Discord
**Do**
- ✅ Give the channel its own webhook and choose what gets posted.
- ✅ Delete the webhook in Discord if its link ever gets out, then make a new one.

**Don't**
- ❌ Don't share the webhook link. Anyone who has it can post in your channel.

## First server
1. Press **New server** (Ctrl+N), pick a preset, and type a name and, if you have one, your domain.
2. Accept the Minecraft EULA and press **Create server**. The server files and Java are downloaded for you.
3. Press **Start**, then copy the address at the top of the server's page.

Right-click a server in the side bar to start, stop, back up or copy its address. Ctrl+1 to 9 opens a server, Ctrl+0 the Status page.

## Any Minecraft version
Click the version when you make a server to see the whole list, and type to search it. **Show test versions** adds snapshots, pre-releases and previews.

- **Java** goes back to 1.2.5. Mojang offers no server download for anything older.
- **Paper, Fabric, Quilt, Forge and NeoForge** list the versions their makers offer. Forge goes back to 1.6.1.
- **Bedrock** lists the older versions Mojang still offers. Friends need the same version, and phones and consoles usually update by themselves. A few, like 1.14, lock their world while they run, so their automatic backups are made when the server stops or goes to sleep.
- The map and player positions need Java 1.13 or newer.
- Versions 1.7 to 1.18 had a dangerous hole in their chat log (Log4Shell). The app closes it.
- To move to a newer version, open **Settings**. The app makes a backup first. Worlds can't go back to an older version.

## Files
The **Files** tab shows everything in the server's folder. Double-click a text file, like `server.properties`, to edit it, then press **Save** (Ctrl+S). Restart the server to use the change.

You can add files by dropping them in, and make, rename or delete them. Deleted and replaced files go to the Recycle Bin. Stop the server before renaming, deleting or replacing.

## Friends and your own domain
Open the **Share** tab.
- **Get a free address** gives friends an address that works from anywhere, through [playit.gg](https://playit.gg). You approve it once in your browser, as a guest or with an account. Your router and home address stay out of it. The app downloads playit's own program (8 MB) and runs it only while a server uses such an address. On a server for both Java and Bedrock, it carries the Java players only.
- A tunnel address you already have goes under **Another tunnel**. Start the server first: the app only saves it if it really leads to your server. Typing a name there does not create an address.
- **Use my router instead** asks your router to open the port. It is a little faster, but many routers and internet providers don't allow it.
- **On this PC**, join with `localhost`. On your home Wi-Fi, use the home network address in the **Share** tab.
- **Custom domain**: type a domain you own, or a free one from duckdns.org, and add the records shown. Or save a Cloudflare or DuckDNS token in **App settings** and the app keeps the address up to date.
- A made-up domain doesn't work: it leads to somebody else's computer, and Minecraft says "Connection timed out". The app checks your domain and only gives it to friends once it leads to your PC.
- **Host together** lets any friend start the same world, without sending it each time. Only one PC runs it at a time.
  1. The person with the newest world stops the server, presses **Choose shared folder** and picks an empty folder that you all share through Dropbox, OneDrive, Google Drive or a home network. Everyone needs permission to edit it.
  2. Everyone else presses **New server**, then **Join a shared world**, and picks the same folder. Then they press **Get a free address** if they have none yet. A server you handed over before continues in the same place.
  3. Whoever presses **Start** first hosts. The others see who is hosting and at which address in **Share**.
  4. After stopping, leave the PC on until the folder has finished syncing. Everyone needs version 1.3 or newer.

**Edit name and address**, next to the address at the top, changes the name, the coloured message in the server list, the server icon and the domain.

## Handing a server to someone else
In the **Share** tab press **Send to a friend** and give them the code. They choose **New server**, then **Get a friend's server**. World, settings, mods and player lists go straight from your PC to theirs, encrypted, and the code works once. Keep the code window open until it's done. Your copy is paused until they send the server back the same way; it then continues in the same place, with your older copy in **Backups**. If your friend can't reach your PC directly, the encrypted data goes through the public relay of [Magic Wormhole](https://magic-wormhole.readthedocs.io), so no router setup is needed. You both need the newest Copperlight. For very big worlds, use **Save as a file** to be kind to the relay.

## World and Minecraft settings
- **World** tab: time and weather, seed, a new world, your own world from a folder or zip, world border, and every game rule. Rules apply at once, or at the next start when the server is off.
- **Settings** tab: everything in `server.properties` in plain words, with a search box and a way back to each default. These apply after a restart.

## Java and Bedrock together
Pick the "Java + Bedrock together" preset, or turn on **Let Bedrock players join too** when you make a Paper server. Bedrock players use the port shown in the Share tab.

The Copperlight bridge that lets them in uses Geyser's engine (MIT licence, geysermc.org). It runs beside the server instead of inside it, starts when a Bedrock player looks at the server or joins, and closes after 10 quiet minutes. If the whole server is asleep, the first Join wakes it and usually times out; joining again after about half a minute works.

## Players
The **Players** tab shows where each player is, their game mode, health and level. **View details** opens the inventory and armour. You only look; nothing can be changed there. On a Bedrock server the app first asks to add a small helper add-on. Item pictures come from Mojang's own game file (about 40 MB, downloaded once per version).

**Everyone who played here** lists playtime, visits, first and last time seen, and bans with their reason, even after they are lifted. It counts from the day you start using this version. Bans are listed for Java servers only.

## Map
The **Map** tab shows the world from above, with a dot for each player. Drag to move, use the wheel to zoom, and click a player's name to jump to them. While someone plays and the page is open, the world is saved once a minute so the picture stays current. Java servers only: Bedrock stores its worlds in a way the app can't read yet.

## When the server feels slow
On the **Status** tab press **Find what's slow** while it lags. After 15 seconds you see which mod, plugin, machine or crowd takes the time, and where the most crowded places are. Java servers only. The first time after updating the app, restart the server once.

## Tasks and Discord
The **Tasks** tab runs announcements, commands, backups and restarts at set times or again and again. Tasks only run while the server is up, not while it sleeps.

**Discord messages** posts a card with a picture when the server starts, stops, sleeps or crashes, and shows who is playing. The card gives your domain or tunnel address if you set one up, never your bare home address. You don't make or host a bot: in Discord open Server Settings, Integrations, Webhooks, press New Webhook, copy its URL and paste it in the app. The messages come from your PC, so they stop while the app is closed.

## Guide
**Guide** in the side bar lists what to do and what not to do.

## Themes
- **Badge**: every server shows a coloured badge. Green means online and friends can join, yellow means starting or stopping, blue means asleep, red means crashed and grey means offline.
- **Text size**: choose Normal, Large or Extra large in **App settings**.

**Themes** in the side bar has nine moving themes, each in light and dark, and a maker for your own. The movement stops while another window is in front, and can be switched off.

## Low power
Servers sleep when empty and wake when someone joins. Status checks don't wake them.
