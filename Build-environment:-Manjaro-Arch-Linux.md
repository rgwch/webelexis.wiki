### Install Java
   
     sudo pacman -S jdk8-openjdk
  
### Install vert.x

Download [vert.x 2.1.5](http://vertx.io) and untar in a suitable directory

add the following lines to ~/.bashrc:

     export VERTX_HOME=path-to-vertx-directory
     export PATH=$PATH:$VERTX_HOME/bin
     export VERTX_MODS=$VERTX_HOME/mods

edit the file `$VERTX_HOME/conf/langs.properties and change the line

      scala=io.vertx~lang-scala~1.0.0:org.vertx.scala.platform.impl.ScalaVerticleFactory
        to
      scala=io.vertx~lang-scala_2.10~1.1.0-M1:org.vertx.scala.platform.impl.ScalaVerticleFactory

### Install build tools

     sudo pacman -S git
     sudo pacman -S mongodb
     sudo pacman -S nodejs
     npm install -g rimraf
     npm install -g mkdirp

  
Notes: 
* if an installer complains about a missing "strip" program: install 'binutils' first: `sudo pacman -S binutils`
* on some minimal Arch/Manjaro Linuxes (e.g. Manjaro Netinstall), your will also miss 'fakeroot'. Install it with `sudo pacman -S fakeroot`

### IDE and/or editor as needed

[Eclipse](http://www.eclipse.org)
[Brackets](http://www.brackets.io)

Atom: `yaourt -S atom-editor`
