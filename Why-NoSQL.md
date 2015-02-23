SQL databases were great when Elexis was initially developed. They are fast and reliable. But there are some drawbacks.

* Backup takes time and ist not done frequently, because it slows down the work of the running clients
* Mirroring ist difficult and expensive
* Since Elexis is an extensible system, there is frequently need for additions to the database or modifications of the layout. Such things are difficult and error prone. 
* Scaling is difficult
* The SQL way to access our kind of data is somewhat "unnatural": An electronic medical record 