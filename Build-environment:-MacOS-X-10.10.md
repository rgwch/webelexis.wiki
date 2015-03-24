### Install Java

[http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

### Install Homebrew

    ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

### Install vert.x

Download [vert.x](http://vertx.io/downloads.html) and unzip it into any suitable directory. 

     echo export VERTX_HOME=path-to-vertx-directory >>~/.bashrc
     echo export PATH=$PATH:$VERTX_HOME/bin >>~/.bashrc
     echo export VERTX_MODS=$VERTX_HOME/mods >>~/.bashrc
     source ~/.bashrc
     mkdir $VERTX_HOME/mods

### Install build tools

    brew install git
    brew install vertx
    brew install mongo
    brew install node

### Install IDE/editors as needed

Eclipse [(JEE recommended)](https://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/luna/SR2/eclipse-jee-luna-SR2-macosx-cocoa-x86_64.tar.gz)

Brackets:

[http://brackets.io](http://brackets.io)

### Optional Compile tool 

[Codekit](https://incident57.com/codekit/)