## Development environment

Webelexis can be build and run on [[Linux|Linux environment]], [[Mac|Mac environment]] and Windows. 64 Bit variants are recommended.

### what you'll need

* [git](http://git-scm.com)
* A [Java 7 or 8 SDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
* A Java IDE for the server side parts. I recommend [Eclipse](http://www.eclipse.org). Actually: Using Java for development is optional. All server side parts are Vert.x Verticles or Modules, thus using Scala, Ruby or Groovy would be perfectly ok. But you still need the java runtime to execute Vert.x and its modules.
* An Editor for the Client side stuff. This can be the IDE or a separate program. I recommend [Adobe Brackets](http://brackets.io).
* A Browser to run and debug the client side code. I recommend [Google Chrome]
(https://www.google.com/chrome/browser/desktop/index.html)
* A working and Running Elexis Server, either Mysql or PostgreSQL based.
* [gradle](https://gradle.org).
* [Vert.x](http://vertx.io) 
* [MongoDB](http://www.mongodb.org)


### how to begin

Make sure you have the following environment variables set, if the install process didn't already:
* VERTX_HOME: To the base directory of Vert.x
* VERTX_MODS: A directory for Vert.x to store generated and downloaded modules.
If you don't set VERTX_MODS, vert will create a 'mods' directory in the current directory, when you start it.

Next step: find the langs.properties file in your vert.x configuration directory (usually $VERTX_HOME/conf) and change the line starting with "scala" to:

    scala=io.vertx~lang-scala_2.10~1.1.0-M1:org.vertx.scala.platform.impl.ScalaVerticleFactory

Then, try an an initial download and launch:

     git clone https://github.com/rgwch/webelexis.git webelexis
     cd webelexis/webelexis-agenda
     gradle runMod

On first launch, this will take some time do download dependencies.

After compiling, gradle will complain that there is no conf.json. Copy config_sample.json to conf.json and edit the entries. Make sure to produce a valid JSON file. You can paste it into [jsonlint](http://jsonlint.com) to check.

Run again 'gradle runMod' and now it should launch the Server modules. Start your favorite browser and point it to localhost:2015. You should see an empty webelexis Agenda. (2015 ist the default port for Webelexis, which happens to be also the year, when Webelexis was launched. Of course you can always define a different port.)

 
#### troubleshooting
"ch.webelexis.agenda.Server not found" - you have probably not the correct java version. Check java -version.
If you still have trouble, try 'gradle clean', 'gradle compile' and 'gradle runMod'
Give it some time. On first launch (and always after 'gradle clean'), it loads referenced modules silently in the background. This are quite large amounts and depending on your network speed, it might take 5 minutes or more, until all modules are ready.

### Authorization
If you want authenticate users, you'll need your mongodb server running. If it is not already launched, try

     mongod --dbpath <your favorite database directory>

Then launch the mongo db console,  and insert your first user:

    mongo
    use webelexis
    db.users.insert({username: "someName", password: "yourSecretPassword"})

That's all. Notice that, other than with traditional databases, you had not to setup any tables, schemas etc. If you want to check what you've just inserted, try, still from the mongo console:

   db.users.find()

The username and the password you provided will now be an authorized user of the webelexis agenda.
