### install java

Since JDK8 is at time of this writing not part of Ubuntu, you have to install it from oracle. 

     sudo add-apt-repository ppa:webupd8team/java
     sudo apt-get update
     sudo install oracle-java8-installer

or download jdk8 from [Oracle](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) and install [manually](http://wiki.ubuntuusers.de/Java/Installation/Oracle_Java/Java_8)

### Install build tools
     
     sudo apt-get install mongodb
     sudo apt-get install git
     sudo apt-get install maven
     sudo apt-get install software-properties-common  # not in all ubuntu derivatives necessary
     sudo apt-get install python-software-properties  # not in all ubuntu derivatives necessary
     sudo apt-add-repository ppa:chris-lea/node.js
     sudo apt-get update
     sudo apt-get install nodejs

Warning: "apt-get install nodejs" from the original ubuntu repository (i.e. WITHOUT previously adding chris lea's PPA) did not work on my system. Instead it produced a "weird error" (indeed, this was npm's error message).

    