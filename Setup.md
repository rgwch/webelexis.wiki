## Development environment

Webelexis can be build and run on Linux, [[Mac|Mac environment]] and Windows. 

### what you'll need

* [git](http://git-scm.com)
* A [Java 8 SDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
* A Java IDE for the server side parts. I recommend [Eclipse](http://www.eclipse.org).
* An Editor for the Client side stuff. This can be the IDE or a separate program. I recommend [Adobe Brackets](http://brackets.io).
* A Browser to run and debug the client side code. I recommend [Google Chrome]
(https://www.google.com/chrome/browser/desktop/index.html)
* A working and Running Elexis Server, either Mysql or PostgreSQL based.
* [gradle](https://gradle.org).
* [Vert.x](http://vertx.io) 


### how to begin

find the langs.properties file in your vert.x configuration directory (usually $VERTX_HOME/conf) and change the line starting with "scala" to:

    scala=io.vertx~lang-scala_2.10~1.1.0-M1:org.vertx.scala.platform.impl.ScalaVerticleFactory

Then, try an an initial download and launch:

     git clone https://github.com/rgwch/webelexis.git webelexis
     cd webelexis
     gradle runMod

On first launch, this will take some time do download dependencies.

Then, launch your favorite browser and point to localhost:8080. You should see an empty webelexis Agenda.

copy config_sample.json to conf.json and edit the entries. Be careful to have a valid json file. You can paste it into www.jsonlint.com to check.
 
troubleshooting
"ch.webelexis.agenda.Server not found" - you have probably not the correct java version. Check java -version.
