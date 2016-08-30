This page contains instructions on how to use plugins that depend on external libraries.

There is a library manager present in Glowstone, which automatically downloads the MySQl and SQLite libraries with no extra configuration. An extra config option for custom libraries is being worked on. Until then, this is a workaround for including missing libraries into Glowstone.

Basically, you need to add jars to the classpath. The general format for this is:

```
java -cp glowstone.jar:library1.jar:library2.jar net.glowstone.GlowServer
```

**On Windows**, use `;` instead of `:` to separate file names.

```
java -cp glowstone.jar;library1.jar;library2.jar net.glowstone.GlowServer
```

Where "glowstone.jar" is what would be in the -jar parameter before, and library1.jar / library2.jar are two optional libraries. You can add as many libraries as you want, just separate their names with colons or semicolons (depends on the system). 

## log4j2

Some plugins make use of Log4j, a logging framework used by CraftBukkit since Minecraft 1.7. Glowstone does not use Log4j, so plugins expecting it to exist may fail. As a workaround, the Log4j jars can be included to allow the plugins to load, but no log filtering (such as filtering passwords) or other functionality that is performed through Log4j will have any effect.

Files:

* [log4j-core-2.0-rc2.jar](https://libraries.minecraft.net/org/apache/logging/log4j/log4j-core/2.0-rc2/log4j-core-2.0-rc2.jar)
* [log4j-api-2.0-rc2.jar](https://libraries.minecraft.net/org/apache/logging/log4j/log4j-api/2.0-rc2/log4j-api-2.0-rc2.jar)

Start Script:

```
java -cp glowstone.jar:log4j-core-2.0-rc2.jar:log4j-api-2.0-rc2.jar net.glowstone.GlowServer
```
