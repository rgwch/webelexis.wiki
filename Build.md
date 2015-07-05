# Webelexis

Note: With the migration to vert.x 3.0, the build process simplified quite a bit. If you used Webelexis-base 0.x with vert.x 2.1.x, please check this documentation.

### Prerequisites

Check the Build Environment for [Mac](https://github.com/rgwch/webelexis/wiki/Build-environment:-MacOS-X-10.10), [Manjaro Linux](https://github.com/rgwch/webelexis/wiki/Build-environment:-Manjaro-Arch-Linux), or [Ubuntu/Debian](https://github.com/rgwch/webelexis/wiki/Build-environment:-Ubuntu-Debian-Linux) to install the tools needed.

On other systems, refer to the documentation of node.js on how to install the respective tool chain

### Install Editor or IDE as needed

Idea: [https://www.jetbrains.com/idea/](https://www.jetbrains.com/idea/)

Eclipse: [http://www.eclipse.org](https://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/luna/SR2/eclipse-jee-luna-SR2-macosx-cocoa-x86_64.tar.gz)

Atom: [http://atom.io](http://atom.io) 

Brackets: [http://brackets.io](http://brackets.io) (There is also a Jade plugin available)

### install build tools
 
    npm install -g mimosa


### Checkout webelexis and let maven fetch and install all you need:

     git clone https://github.com/rgwch/webelexis
     cd webelexis/webelexis-server
     mvn package  # This will take a long time on first run  

### Try it out with:
    
     cd target
     java -jar webelexis-server-x.y.z.jar

Webelexis will write a file named cfglocal.json and exit. Open it with a text editor and edit entries to match
your system. Then launch webelexis again: `java -jar webelexis-server-x.y.z.jar`

If this works, you should be able to see webelexis if you navigate your browser to `localhost:2015`.

## Next steps

To [[authenticate users|Authentication, Authorization and Security]], you'll need your mongodb server running. If it is not already launched, try

     mongod --dbpath <your favorite database directory>

Then launch the mongo db console,  and insert your first user:

    mongo
    use webelexis
    db.users.insert({username: "someName", password: "yourSecretPassword", roles=["admin"]})

That's all. Notice that, other than with traditional databases, you had not to setup any tables, schemas etc. If you want to check what you've just inserted, try, still from the mongo console:

   db.users.find()

The username and the password you provided will now be an authenticated user of the webelexis agenda.

Find more on this topic in the document on [security and authentication](https://github.com/rgwch/webelexis/wiki/Authentication,-Authorization-and-Security)
    
### Folder layout

- src/** 
    * `src/main/` - everything that gets processed and goes into the final distribution
    * `src/main/web` - the raw (unprocessed) contents of the website.
    * `src/main/web/app` - the javascript source files - will processed and written to `dist/web/app`.
    * `src/main/web/components` - folders with webelexis components, each consisting of at least a `*.js` and a `*.jade` file. JavaScript files will be processed and placed to `dist/web/components/*`, while the jade files will be compiled to `dist/web/tmpl/*.html`
    * `src/main/web/css/*, fonts/*, img/*, lib/*` - will all copied to respective directories in dist/web
    * `src/main/java` - java source files. will be compiled to `dist/*`
    
    
- dist/**
    * dist/web - The contents of the resulting website
    
