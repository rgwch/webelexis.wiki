## Webelexis
### Taking [Elexis](http://www.elexis.ch) to the web

The OpenSource physician's practice software '[Elexis](http://www.github.com/elexis)' has become one of the major players in the swiss medical software market. Since its launch in 2005 it grew from a one-man-show to a project, powered by an OpenSource Community, generously led bei [Niklaus Giger](http://www.github.com/ngiger), and a commercial Company, [Medelexis AG](http://www.medelexis.ch).

Webelexis, being primarily a hobby project and a playground for me, tries to develop a new approach to some of the features of Elexis, mainly a web based surface (hence the name 'Webelexis'). At this time, I don't know wether this will go somewhere, but, well, here are the basic ideas:

 * create a user interface based on modern techniques, which should be usable with PC's as well as with mobile devices. ([[Why?|Why a web based UI]])

* create a user concept that allows sharing of well defined extracts of the contained sensitive data in a secure manner. ([[Why?|Why sharing data]])

* migrate to a modern distributed NoSQL-Database. ([[Why?|Why NoSQL]])

* Allow a soft migration. The user should be able to use the legacy system in parallel. ([[Why?|Why soft migration]])

Well, of course nothing of these ideas exists now and probably not all of these will survive until the final product. Until now, I've made some preliminary [[design-decisions|Decisions]], and the only existing part is a public Calendar View (subproject [[webelexis-agenda|Webelexis-Agenda]]).

If you'd like to be part of this, you're welcome. Probably you would like to check the most important [[tasks|Tasks]] first?