### Install Yaourt

    sudo pacman -S yaourt

### Install vert.x

Download recent [vert.x](http://vertx.io) and untar in a suitable directory

add the following lines to ~/.bashrc:

     export VERTX_HOME=path-to-vertx-directory
     export PATH=$PATH:$VERTX_HOME/bin
     export VERTX_MODS=$VERTX_HOME/mods

edit the file `$VERTX_HOME/langs.properties and change the line

      scala=io.vertx~lang-scala~1.0.0:org.vertx.scala.platform.impl.ScalaVerticleFactory
        to
      scala=io.vertx~lang-scala_2.10~1.1.0-M1:org.vertx.scala.platform.impl.ScalaVerticleFactory

### Install build tools

     sudo pacman -S jdk8-openjdk
     sudo pacman -S git
     sudo pacman -S mongodb
     sudo pacman -S nodejs
  
### IDE and/or editor as needed

[Eclipse](http://www.eclipse.org)
[Brackets](http://www.brackets.io)