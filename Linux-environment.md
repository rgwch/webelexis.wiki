Since there are many Linux distros around, I can't describe the setup for all of them. Here are two of the widest used systems:

## Debian/Ubuntu variants

    sudo apt-get update
    sudo apt-get upgrade
    sudo add-apt-repository ppa:webupd8team/java
    sudo apt-get update
    sudo apt-get install oracle-java8-installer
    sudo apt-get install git
    sudo apt-get install gradle
    sudo apt-get install mongodb

Then follow the instructions [here](http://vertx.io/install.html) to install Vert.x

## Arch Linux/Manjaro variants

    sudo pacman -Syu
    sudo pacman -S jdk8-openjdk
    sudo pacman -S git
    sudo pacman -S gradle
    sudo pacman -S mongodb
    yaourt -S vertx

(if you don't have yaourt installed, either install it (pacman -S yaourt), or follow the instructions on the [vertx.io](http://vertx.io/install.html) site to install Vert.x manually