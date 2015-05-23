### install java

     sudo apt-get install openjdk-7-jdk

JDK8 is not part of Ubuntu. If you want it, you'll need to add it manually.

     sudo add-apt-repository ppa:webupd8team/java
     sudo apt-get update
     sudo install oracle-java8-installer

or download jdk8 from [Oracle](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) and install [manually](http://wiki.ubuntuusers.de/Java/Installation/Oracle_Java/Java_8)

### Install vert.x

Download [vert.x](http://vertx.io/downloads.html) and unzip it into any suitable directory. 

add the following lines to `/home/<your name>/.profile`
     
     export VERTX_HOME=path-to-vertx-directory
     export PATH=$PATH:$VERTX_HOME/bin
     export VERTX_MODS=$VERTX_HOME/mods

open the file `$VERTX_HOME/conf/langs.properties`and change the line

     scala=io.vertx~lang-scala~1.0.0:org.vertx.scala.platform.impl.ScalaVerticleFactory
            to
     scala=io.vertx~lang-scala_2.10~1.1.0-M1:org.vertx.scala.platform.impl.ScalaVerticleFactory

### Install build tools
     
     sudo apt-get install mongodb
     sudo apt-get install git
     sudo apt-get install software-properties-common  # not in all ubuntu derivatives necessary
     sudo apt-get install python-software-properties  # not in all ubuntu derivatives necessary
     sudo apt-add-repository ppa:chris-lea/node.js
     sudo apt-get update
     sudo apt-get install nodejs

Warning: "apt-get install nodejs" from the original ubuntu repository (i.e. WITHOUT previously adding chris lea's PPA) did not work on my system. Instead it produced a "weird error" (indeed, this was npm's error message).

    