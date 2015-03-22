Since there are many Linux distros around, I can't describe the setup for all of them. Here are two of the widest used systems:

## Debian/Ubuntu variants

    sudo apt-get update
    sudo apt-get upgrade
    sudo add-apt-repository ppa:webupd8team/java
    sudo apt-get update
    sudo apt-get install oracle-java8-installer
    sudo apt-get install git
    sudo apt-get install mongodb
    sudo apt-get install python-software-properties
    sudo apt-add-repository ppa:chris-lea/node.js
    sudo apt-get update
    sudo apt-get install nodejs

Then follow the instructions [here](http://vertx.io/install.html) to install Vert.x

## Arch Linux/Manjaro variants

    sudo pacman -Syu
    sudo pacman -S jdk8-openjdk
    sudo pacman -S git
    sudo pacman -S mongodb
    sudo pacman -S nodejs
    yaourt -S vertx

Notes: 
* if you don't have yaourt installed, you can install it via 'pacman -S yaourt'
* if yaourt complains about a missing "strip" program: install 'binutils' first: `sudo pacman -S binutils`
* on some minimal Arch/Manjaro Linuxes (e.g. Manjaro Netinstall), your will also miss 'fakeroot'. Install it with `sudo pacman -S fakeroot`

this installs vertx at '/opt'. You'd probably like to add 'export VERTX_HOME=/opt/vertx' to your .bashrc and add '$VERTX_HOME/bin' to your path:

    Add the following lines to .bashrc
    export VERTX_HOME=/opt/vertx
    export PATH=${PATH}:${VERTX_HOME}/bin