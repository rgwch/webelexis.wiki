### install java

### Install build tools

     sudo apt-get install software-properties-common
     sudo apt-get install python-software-properties
     sudo apt-add-repository ppa:chris-lea/node.js
     sudo apt-get update
     sudo apt-get install nodejs

Warning: "apt-get install nodejs" from the original ubuntu repository (i.e. WITHOUT previously adding chris lea's PPA) did not work on my system. Instead it produced a "weird error" (indeed, this was npm's error message).

     sudo apt-get install mongodb
     sudo apt-get install git