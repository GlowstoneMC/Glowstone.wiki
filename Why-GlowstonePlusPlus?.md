## I'm coming from Glowstone. Why should I use Glowstone++?

Check out our [list of features](https://github.com/GlowstonePlusPlus/GlowstonePlusPlus/wiki/Current-Features). We've added tons of new features and fixed a lot of bugs. We've improved performance in some areas, notably, we fixed some Netty resource leaks, and we've made it so that chunks fully unload. Before, chunks would stay in memory, and Glowstone's memory usage would slowly increase. Now, Glowstone++'s memory usage stays around 500MB.

More plugins will work with Glowstone++, as it supports Glowkit, Bukkit, Spigot, and PaperSpigot plugins natively. It also has first class support for Bukkit2Sponge, which adds Sponge plugin support.

The way we develop is different. We prefer faster development, except for versioned long time support releases. This means we'll catch bugs faster in the wild, rather than handling a PR for a long time that might not even find many bugs. Of course, PRs will be reviewed for general code quality, formatting, performance, and security, but we will not expect contributions to be perfect. If you make a reasonable contribution, you will get direct push access to our repo, as guided by our CONTRIBUTING.md.

## I'm coming from Spigot/CraftBukkit/PaperSpigot. Why should I use Glowstone++?

Before we explain the benefits of moving to Glowstone++, we would like to say that Glowstone++ is not complete and you will notice a lot of missing features from moving from your Bukkit-based server. We also do not support nms or craftbukkit code.

Glowstone++ is completely open source. We don't depend on internal Minecraft code, all of it is original. This also means our code is a lot simpler and a lot more optimized in most places than CraftBukkit and Minecraft.

Just because Glowstone++ is written from scratch doesn't mean you'll sacrifice plugin compatibility. Glowstone++ supports Bukkit, Spigot, and PaperSpigot plugins natively, and provides first class support for Bukkit2Sponge, which provides Sponge plugin support.

If you're a developer, you'll find contributing a lot easier than with CraftBukkit, as there is no hard to read code or a need to maintain a minimal diff. You could even modify Glowstone++ for private use, to strip away or enhance parts of Glowstone++ to your server's specific needs.