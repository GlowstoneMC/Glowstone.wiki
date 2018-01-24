This page documents code style guidelines. For general contributing guidelines, see [[Contributing]].

# Code Guidelines
* The indentation should solely consist of 4 spaces instead of tabs.
* No trailing whitespaces for code lines, comments or configuration files.
* No CRLF line endings, only LF is allowed.
  * For Windows-based machines, you can configure Git to do this for your by running `git config --global core.autocrlf true`. The GitHub app does this automatically.
  * If you're running a Linux or macOS, you should run `git config --global core.autocrlf input` instead.
  * For more information about line feeds, see [this article](http://adaptivepatchwork.com/2012/03/01/mind-the-end-of-your-line/).
* Avoid nested code structures.
* All files must end with a new line.
* No wildcard imports.
* Lines should not exceed a length of 100 characters.
* Generally, follow [Google style guidelines](https://google.github.io/styleguide/javaguide.html). The above are based on an old version of those guidelines.

To validate the code style in your branch, run the Maven checkstyle plugin (see below). This is also executed automatically when you build the project.

```
mvn checkstyle:checkstyle
```

# Javadoc Guidelines
* `@Override` methods should not have docs. They inherit their parent's docs.
* Public and protected methods on public classes should have docs.
* Private methods should have docs when their function is non-obvious.
* Public classes except protocol internals should have docs.
* Fields on classes that are not simple data structures should have docs.

Basically, when in doubt, docs.

# Weird Specifics
* In the message codecs, each read from the buffer should be assigned to a variable before the message is constructed. Avoid constructs like `return new XMessage(buffer.readInt());`