## The problem

When you run Glowstone in your IDE, depending on your configuration, you might not be able to type anything into the console.

## Why this happens

This happens because of the library jline. This library thinks the console of your IDE isn't supported.

## The solution

Just add to the VM options / parameters the parameter `-Djline.terminal=jline.UnsupportedTerminal`. Then it should work. 