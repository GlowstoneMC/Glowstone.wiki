## The problem

If you try to run Glowstone++ in your IDE, it should work. But you can't type anything into the console.

## Why it this happens

This happens because of the library jline. This library thinks the console of your IDE isn't supported.

## The solution

Just add to the VM options / parameters the parameter `-Djline.terminal=jline.UnsupportedTerminal`. Then it should work. 