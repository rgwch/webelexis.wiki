### Install Java
   
     sudo pacman -S jdk8-openjdk
  
### Install build tools

     sudo pacman -S git
     sudo pacman -S mongodb
     sudo pacman -S npm
  
Notes: 
* if an installer complains about a missing "strip" program: install 'binutils' first: `sudo pacman -S binutils`
* on some minimal Arch/Manjaro Linuxes (e.g. Manjaro Netinstall), your will also miss 'fakeroot'. Install it with `sudo pacman -S fakeroot`

### IDE and/or editor as needed

[Eclipse](http://www.eclipse.org)
[Brackets](http://www.brackets.io)

Atom: `yaourt -S atom-editor`
