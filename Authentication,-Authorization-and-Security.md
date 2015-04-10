### Authorization model

Webelexis uses a role based authorization model: A user has one or more roles, and a resource has exactly one required role. A User has access to a resource only if they have a role matching the required role of that resource.

Roles are simply strings. Only one of them is predefined: "guest". An anonymous user or a user without credentials always has the role "guest". All other roles are defined in the cfglocal.json of the server.

Example:

        "patient":{
           "icpc-problems": true,   // load problem list (Plugin ICPC is installed)
            "stickynotes": true,    // load sticky notes (Plugin "haftnotizen" is installed)
            "stickers": true,	    // load stickers
            "prescriptions": true,  // load prescriptions
            "lab": true,            // load lab values
            "role":"user"           // required role to use this module
          }


### Authentication

Authentication of users happens via local login or "SignIn with google". In the latter case the users remains logged in even between computer shutdowns until the "google sign in" token expires or they log out explicitly.
In both cases a user account on the server must exist before login is possible. There is no option to create a user account from the client side (due to the nature of webelexis, the number of authorized user ist limited anyway and a manual check if a given person should have access rights is required in any case). So the administrator must create user accounts manually on the server side.

In case of a local account, a username and a password are required. In case of a google account, the e-mail-address of the google account is the webelexis username.

To enable "Sign in with Google", a valid [Google ClientID](https://developers.google.com) must be set in the section "bridge" of cfglocal.json. If no such ID is given, no "Sign in with Google" Button is created and the protocol to authenticate users with Google is disabled.

Example:

     "googleID": "3aa2352634636aasf.apps.googleusercontent.com"

### User management

User accounts are held in a [mongo](http://www.mongodb.org) database. Installing a mongodb server is trivial (`brew install mongo` on Mac, `sudo pacman -S mongodb` in Arch Linux, `sudo apt-get install mongodb` in Ubuntu, installer in Windows). 
User accounts can be created from the mongodb shell:

    mongo
    use webelexis
    db.users.insert({"username": "someone@gmail.com", "roles":["user","admin"]})

or, in case of a local account:

    db.users.insert({"username": "someone", "password":"something", "roles":["user", "editor"]})

The system will encrypt the password on first use, and will store only encrypted passwords if the user applies a "change password" request.

### Security

#### Encryption

Since Webelexis does not encrypt data transfer, connection should only go via secure paths (connect via https or through VPN) Setup of the webelexis server to use https is quite [easy](http://vertx.io/core_manual_java.html#https-servers). The only problem is that browsers will complain about self signed certificates (which should not really be an issue if administrator and users are knowing each other which is usually the case in the field Webelexis is made for.)

#### Protection

The "bridge" section in cfglocal.json defines, which messages are accepted via the http server (for messages between Webelexis parts within the same LAN, no restrictions apply).

Example:

        "inOK": [ // allowed inbound messages (all other will be blocked)
            {
                "address": "ch.webelexis.session.login"
            }, {
                "address": "ch.webelexis.session.logout"
            }, {
                "address": "ch.webelexis.publicagenda"
            },{
                "address": "ch.webelexis.privateagenda"
            }, {
        	"address": "ch.webelexis.patient"
        	}
            ], // allowed outbound messages
            "outOK": [],