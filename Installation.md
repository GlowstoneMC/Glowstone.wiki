# Glowstone Installation

Installing Glowstone is as easy as installing any other server software.

## Install Java
Install [Oracle Java 8](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html) (recommended). If you're running a Linux distro, look into installing Oracle Java through your package manager before using these downloads. But, if you really don't want Oracle Java, you can use [OpenJDK](http://openjdk.java.net/install/). Note: We require Java 8 update 101 or greater. Our Maven repository uses a Let's Encrypt HTTPS certificate, and Let's Encrypt was added to the Java truststore in update 101. Without this truststore, our library manager fails to pull dependencies from our server, due to an SSL security error.

Confirm that you have Java 8 by running `java -version` in your system's command prompt/terminal. You should see something like `java version "1.8.0_121"` at the top. As long as it includes `1.8`, and the number after the `_` is more than 101, you're good.

If you installed Java 8 on macOS, but `java -version` is showing an older version, run
```bash
sudo mv /usr/bin/java /usr/bin/java-1.6
sudo ln -s '/Library/Internet Plug-Ins/JavaAppletPlugin.plugin/Contents/Home/bin/java' /usr/bin/java
```

For more details, see [this guide](https://gist.github.com/johan/10590467).

## Install Glowstone

1. Download the latest build of [Glowstone](https://bamboo.gserv.me/browse/GSPP-SRV/latest/artifact/shared/Version-Independent-Server-JAR/glowstone.jar).
2. Move the jar file to your server folder. If you drop and run the jar in your current server folder, it will automatically migrate most settings to Glowstone.

### Windows
Using a text editor like Notepad, create a new start script named `start.bat` to launch the jar file:  

```batch
@echo off  
java -Xms1G -Xmx1G -XX:+UseG1GC -XX:MaxGCPauseMillis=30 -jar glowstone.jar
pause
```
Make sure you select `All Files` as the file type in the save window.

Finally, double click the `start.bat` file.

### GNU/Linux
Using a text editor like gedit, mousepad, Atom, Sublime Text, nano, (Neo)vi(m), Kate or emacs, create a new start script named `start.sh` to launch the jar file:

```bash
#!/bin/sh  
BINDIR=$(dirname "$(readlink -fn "$0")")  
cd "$BINDIR"  
java -Xms1G -Xmx1G -XX:+UseG1GC -XX:MaxGCPauseMillis=30 -jar glowstone.jar
```

Open terminal, go to your Glowstone folder and enter this command to give the script execute permissions:

```bash
chmod +x start.sh
``` 

Enter this command in the terminal to start the server:

```bash
./start.sh
```

### macOS

Using a text editor like TextEdit, create a new start script named `start.command` to launch the jar file:

```bash
#!/bin/bash  
cd "$( dirname "$0" )"  
java -Xms1G -Xmx1G -XX:+UseG1GC -XX:MaxGCPauseMillis=30 -jar glowstone.jar
```

Open terminal, change current directory by typing `cd` and dragging and dropping the Glowstone folder into terminal window.

At this point it should look like this:

```bash
cd /Users/YourName/YourGlowstoneFolder/Glowstone  
```
If you think that is correct press enter and move to the next step.

Just **type** (do not enter!) this command to give the script execute permissions:

```bash
chmod a+x
```

Drag start.command into the Terminal window. Confirm there is a space between `chmod a+x` and the `start.command` path, and then enter.
Finally, double click the `start.command` file to start the server.

## After thoughts
If you have any trouble setting up, we would be happy to help you on the [forums](https://forums.glowstone.net/), [Discord](https://discord.gg/TFJqhsC), or [IRC](https://webchat.esper.net/?nick=webchat-.....&channels=glowstone&prompt=0). Otherwise, congratulations! You've just installed Glowstone!

* If you can't access your server from your public IP, make sure you have [port forwarded](http://portforward.com/english/applications/port_forwarding/Minecraft_Server/) or used a UPnP port mapper to allow incoming connections to your server.
* For server issues or suggestions, [[create an issue|Opening Tickets]] on Github.  
* By default, all configuration files are in the `config` folder.

## Plugins
Most [Bukkit](http://dev.bukkit.org/bukkit-plugins/), [Spigot](https://www.spigotmc.org/resources/categories/bukkit.4/) and [Paper](https://aquifermc.org/resources/categories/server-plugins.2/) plugins will work on Glowstone. Only plugins that use Paper-Server, Spigot-Server, CraftBukkit or Minecraft code will not work, unless they are designed to fail gracefully. [[Read more|Plugin Compatibility]].