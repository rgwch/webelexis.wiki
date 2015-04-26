Transport Layer Security (TLS), formerly known as Secure Sockets Layer (SSL), is a protocol to identify servers unambiguously, and to encrypt all data traveling between Server and Client transparently.
Similarly, also the client can identify itself unambiguously to the server, if desired (which is usually not the case with public reachable internet resources).

TLS relies on public/private keys: The server presents its public key ("certificate"), and the client uses this key to encrypt communication to the server. Only the server can decrypt the data, since only the server holds the private key for the certificate. To avoid man-in-the-middle attacks, the public key of the server itself is signed with the private key of a trustworthy organization. All browsers check such signatures and issue a warning, if a server's certificate is not signed by such an organization (Since many of these organizations are in fact controlled by the NSA, according to Edward Snowden, they are not really trustworthy, but that's another story)

So, to implement TLS, you first need such a Website Certificate, which is signed by one of these organizations. Such a certificate will cost you a substantial yearly fee.

For testing purposes, or for a private server, you can use a self signed certificate. This won't cost you anything, but a visitor will get a warning of the browser, claiming a bad or invalid certificate.

Here's how to create and use self signed certificates for Webelexis.

* make sure you have a Java JDK (not only a JRE) installed. The JDK contains a program called "keytool", which we need.

1 create a directory .jkeys in the home-directory of the user that will run webelexis.

2 from that directory, type the following command: `keytool -genkey -keyalg RSA -alias webelexis_server -keystore keystore.jks -storepass topSecret -validity 360 -keysize 2048` (of course, you should write your own password instead of "topSecret"). Keytool will then ask you some questions about you and your organization to embed in the certificate, and at the end ask for a password for the key. Here, you should just hit &lt;Enter&gt; to make the key password the same as the keystore password. 

3 In the cfglocal.json of your webelexis installation, enter the following lines in the section "bridge":


        "ssl": true, 
        "keystore-pwd": "topSecret" 

4 That's all. Now, your server is reachable only with https:// (but your browser will warn you about a so-evil self-signed certificate).

### Install an "official" certificate:

1 Generate a key: `keytool -keysize 2048 -genkey -alias webelexis_server -keyalg RSA -keystore keystore.jks`. *IMPORTANT*: Enter keytool's questions as follows: 
    * Common Name (CN), on german systems: "Wie lautet Ihr Vor- und Nachname?" Enter the full qualified name of the website, you want to protect. e.g. www.webelexis.ch (without https:// or http://). Do NOT enter your Name here, otherwise the certificate will be invalid.

    * Organizational Unit (OU), "Wie lautet der Name Ihrer organisatorischen Einheit?" Here you are free to enter whatever you want. E.g. "Praxisname".

    * Organization (O), "Wie lautet der Name Ihrer Organisation?" Enter the Name of the person who is owner of the Domain to protect (as listet with the domain registrar). 

    * Location (L), "Wie lautet der Name Ihrer Stadt oder Gemeinde?" This must be the same plce as listet with the domain registrar as location of the domain's owner.

    * State (ST), "Wie lautet der Name Ihres Bundeslandes?" Enter the name of the "Kanton"/"Bundesland", where the domain's owner is situated. Do NOT enter an abbreviation, e.g. not "ZH" but "Zürich".

    * Country (C), "Wie lautet der Ländercode?" This is a 2-letter ISO abbreviation for the domain holder's country. e.g. "CH".

2 Create a certfication request: `