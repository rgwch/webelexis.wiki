## Decisions, decisions

#### Back End: [vertx](http://vertx.io)

Vertx is a quite new, exciting project. It is a universal tool designed to make the best user of today's hardware. It uses not only the multicore/multithread capabilities of modern servers, but also the power of servers distributed over a network or even the internet. And, most important, there is no multithreading, no deadlocks. You create just a simple bare bone single threaded verticle and vertx does the rest. You don't have


### Data store: [MongoDB](http://www.mongodb.org) and [Mysql](http://www.mysql.com)/[PostgreSQL](http://www.postgresql.org)

We have to use mysql/postgreSQL, because legacy elexis is built on it. But since sql databases are not well suited for the task of a distributed data store, the final goal ist, to migrate to NoSQL. After some evaluating, MongoDB proves best suited for our needs (with [CouchDB](http://couchdb.apache.org) running up).

Vertx, however, a combined [mysql/postgreSQL-Module](https://github.com/vert-x/mod-mysql-postgresql), and a [MongoDB-Persistor](https://github.com/vert-x/mod-mongo-persistor) ready to use.
Downloading, installing and running of such modules is as easy as:

     container.deployModule(<modulen-id>,<Callback>);
