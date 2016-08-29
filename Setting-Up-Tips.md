# Running Glowstone in your IDE
When you run Glowstone in your IDE, depending on your configuration, you might not be able to type anything into the console.

This happens because of the library jline. This library thinks the console of your IDE isn't supported.

Just add to the VM options / parameters the parameter `-Djline.terminal=jline.UnsupportedTerminal`. Then it should work.

# Misc/Tips
Glowstone uses [Lombok](https://projectlombok.org/download.html), a pre-processor for its code. If you are using an IDE, such as Eclipse or IntelliJ IDEA, you will need to install a Lombok plugin.

The permission structure for the files is as follows:
 * Directories have the permission 744
 * Files have the permission 644

[Maven 3.x.x](https://maven.apache.org/download.cgi) must be used. Earlier versions will fail.

Please make sure to read up on the [Code Style](https://github.com/GlowstoneMC/Glowstone/wiki/Code-Style).