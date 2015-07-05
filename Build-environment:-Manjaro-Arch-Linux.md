### Install Java
   
     sudo pacman -S jdk8-openjdk
  
### Install build tools

     sudo pacman -S git
     sudo pacman -S mongodb
     sudo pacman -S npm
     sudo pacman -S maven
  
Notes: 
* if an installer complains about a missing "strip" program: install 'binutils' first: `sudo pacman -S binutils`
* on some minimal Arch/Manjaro Linuxes (e.g. Manjaro Netinstall), your will also miss 'fakeroot'. Install it with `sudo pacman -S fakeroot`

