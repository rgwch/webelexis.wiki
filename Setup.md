## Development environment

### what you'll need

* git to clone the project
* A Java 8 SDK
* A Java IDE for the server side parts. I recommend [Eclipse](http://www.eclipse.org).
* An Editor for the Client side stuff. This can be the IDE or a separate program. I recommend [Adobe Brackets](http://brackets.io).
* A Browser to run and debug the client side code. I recommend [Google Chrome]
(https://www.google.com/chrome/browser/desktop/index.html)
* A working and Running Elexis Server, either Mysql or PostgreSQL based.

---
find the langs.properties file in your vert.x cont-directory and change the line starting with "scala" to:

    scala=io.vertx~lang-scala_2.10~1.1.0-M1:org.vertx.scala.platform.impl.ScalaVerticleFactory
