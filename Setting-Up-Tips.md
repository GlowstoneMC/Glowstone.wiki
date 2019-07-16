## Running Glowstone in your IDE
When you run Glowstone in your IDE, depending on your configuration, you might not be able to type anything into the console.

This happens because of the library jline. This library thinks the console of your IDE isn't supported.

Just add to the VM options / parameters the parameter `-Djline.terminal=jline.UnsupportedTerminal`. Then it should work.

## Java

Glowstone requires Java 8 update 101 or later. We also have support for developing/building on up to Java 1.11.

## Lombok
Glowstone uses [Lombok](https://projectlombok.org/download.html), a pre-processor for its code. If you are using an IDE, such as Eclipse or IntelliJ IDEA, you will need to install a Lombok plugin.

* [IntelliJ Lombok plugin](https://projectlombok.org/setup/intellij)
* [Eclipse Lombok plugin](https://projectlombok.org/setup/eclipse)
* [Netbeans Lombok plugin](https://projectlombok.org/setup/netbeans)
* [Visual Studio Code plugin](https://projectlombok.org/setup/vscode)
* More plugins listed on the [Lombok website](https://projectlombok.org/), under Install > IDEs

## Permissions
The permission structure for the files is as follows:
 * Directories have the permission 744
 * Files have the permission 644

## Maven
[Maven 3.3.9 or later](https://maven.apache.org/download.cgi) must be used. Earlier versions will fail.

You must set VM flags to include `-Xss4m`. You can use the `MAVEN_OPTS` environment variable, or in IntelliJ, set Build, Execution, Deployment > Build Tools > Maven > Runner > VM Options: `-Xss=4m`.

## Code Style
Please make sure to read up on the [[Code Style]].