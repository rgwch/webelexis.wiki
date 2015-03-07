The user interface of Webelexis. At this time it is merely experimental. Unfortunately, set up is a bit tricky, but I'm working on a simpler procedure. First a short introduction.

Browser based software is normally written in JavaScript. People who don't like the somewhat easygoing style of this script language, tend to use some form of preprocessor, like CoffeeScript or TypeScript. Or even huge frameworks like Google's GWT. But in the end, it's always JavaScript going to the browser.
So, in my opinion, you better learn JavaScript to understand, what's going on.

You can write JavaScript code in a simple editor, and you can try it in almost any browser. Even more: Most browsers offer a debugger for your JavaScript code right at your fingertips: Just hit F12 in Firefox or Chrome. (well, this won't work on Mac. There you go to the Menu and select: Developer Tools).

Unfortunately, there are some drawbacks with this approach. The biggest one is: You will end up with a single file of several thousand lines of code for a nontrivial program, and after a while, you won't understand your own code anymore.

Obviously, there's a need to modularize and structurize code. And there is even a standard for this: *AMD* (No, not the Company, but the "Asynchronous Module Definition"). There are several tools to handle AMD compliant JavaScript Modules. I chose [requirejs](http://requirejs.org/). This information should give you a starting point to understand some "strange" lines in the webelexis client-side code.

