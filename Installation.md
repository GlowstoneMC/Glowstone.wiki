# Glowstone Installation

Installing Glowstone is as easy as installing any other server software.
If you drop and run the jar in your current server folder, it will automatically migrate most settings to Glowstone.

##Install Java
Install [Oracle Java 8](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html) (recommended). If you're running a Linux distro, look into installing Oracle Java through your package manager before using these downloads. But, if you really don't want Oracle Java, you can use [OpenJDK](http://openjdk.java.net/install/).

Confirm that you have Java 8 by running `java -version` in your system's command prompt/terminal. You should see something like `version "1.8.0_92"` at the top. As long as it includes 1.8, you're good.

If you installed Java 8 on macOS, but `java -version` is showing an older version, run
```bash
sudo mv /usr/bin/java /usr/bin/java-1.6
sudo ln -s '/Library/Internet Plug-Ins/JavaAppletPlugin.plugin/Contents/Home/bin/java' /usr/bin/java
```
### Windows

1. Install Oracle Java/OpenJDK 8 or higher if you don't have it already from here: [Oracle Java](https://www.java.com/en/download/) or [OpenJDK](https://jdk8.java.net/download.html). (verify Java is installed by running `java -version` in the Command Prompt.) Oracle Java might give better performance.
2. Download the latest build of [Glowstone](https://circleci.com/gh/GlowstonePlusPlus/GlowstonePlusPlus/tree/master).
3. Move the JAR file to your Glowstone folder.
4. Rename the JAR file to glowstone.jar
5. Using a text editor like Notepad, create a new start script (start.bat) to launch the JAR:  

    ```batch
    @echo off  
    java -Xms512M -Xmx768M -jar glowstone.jar
    PAUSE
    ```

6. Double click the start.bat file.

### GNU/Linux

1. [Install OpenJDK 8](http://openjdk.java.net/install/index.html) or higher if you don't have it already. [Instructions for Arch/pacman](https://wiki.archlinux.org/index.php/Java). (verify Java is installed by running `java -version` in a terminal.) Oracle Java might give better performance, but it isn't officially supported by most distros.
2. Download the latest build of [Glowstone](https://circleci.com/gh/GlowstoneMC/Glowstone/tree/master).
3. Move the JAR file to your Glowstone folder.
4. Rename the JAR file to glowstone.jar
5. Using a text editor like gedit, nano, vim, or emacs, create a new start script (start.sh) to launch the JAR:

    ```bash
    #!/bin/sh  
    BINDIR=$(dirname "$(readlink -fn "$0")")  
    cd "$BINDIR"  
    java -Xms512M -Xmx768M -jar glowstone.jar
    ```
6. Open terminal, go to your Glowstone folder and enter this command to give the script execute permissions:

    ```bash
    chmod +x start.sh
    ``` 
7. Enter this command in the terminal to start the server:

    ```bash
    ./start.sh
    ```

### macOS
**Video Instructions: https://www.youtube.com/watch?v=eriTkJiYsYg**

1. Install Oracle Java/OpenJDK 8 or higher if you don't have it already from here: [Oracle Java](https://www.java.com/en/download/), or [OpenJDK](https://jdk8.java.net/download.html). (verify Java is installed by running `java -version` in the Terminal). Oracle Java might give better performance.

>IMPORTANT: Java 8 may not be automatically used in Terminal, follow [these steps](https://gist.github.com/johan/10590467) to check/fix this.

2. Download the latest build of [Glowstone](https://circleci.com/gh/GlowstoneMC/Glowstone/tree/master).
3. Move the JAR file to your Glowstone folder.
4. Rename the JAR file to glowstone.jar
5. Using a text editor like TextEdit, create a new start script (start.command) to launch the JAR:

    ```bash
    #!/bin/bash  
    cd "$( dirname "$0" )"  
    java -Xms512M -Xmx768M -jar glowstone.jar
    ```

6. Open terminal, to change current directory type `cd` and drag and drop the Glowstone folder into terminal window.

    At this point it should look like this:

    ```bash
    cd /Users/YourName/YourGlowstoneFolder/Glowstone  
    ```

    If you think that, that is correct press enter and move to the next step.

7. Just **type** (do not enter!) this command to give the script execute permissions:

    ```bash
    chmod a+x
    ```

8. Drag start.command into the Terminal window. Confirm there is a space between chmod a+x and the start.command path.
9. Double click the start.command file to start the server.

## After thoughts
If you can't access your server from your IP, make sure you have port forwarded or used a UPnP port mapper to allow incoming connections to your server.  
For server issues, [create an issue](https://github.com/GlowstoneMC/Glowstone/wiki/Opening-Tickets) on Github.  
If you have any trouble setting up, we would be happy to help you on the [forums](https://forums.glowstone.net/).

By default, all configuration files are in the `./config` folder of your Glowstone directory.

## Plugins
Most [Bukkit plugins](http://dev.bukkit.org/bukkit-plugins/) and [Spigot-API](https://www.spigotmc.org/resources/categories/bukkit.4/) will work on Glowstone. Only plugins that use Spigot-Server, CraftBukkit or Minecraft code will not work, unless they are designed to fail gracefully. [Read more](https://github.com/GlowstoneMC/Glowstone/wiki/Plugin-Compatibility).