Since the API changed quite a bit, the migration is not trivial.

Let's begin with the simple stuff:

* `org.vertx.java.core.*`  is now `io.vertx.core.*`
* JsonObject's `putXXX(field)` methods are now `put(field)`
* JsonObject's `getObject(field)` is now `getJsonObject(field)`
* Jsonbject's `getArray(field)` is now `getJsonArray(field)`

Then, go to less trivial stuff:

* `EventBus#registerHandler(address,handler)` is now `EventBus#consumer(address,handler)`
* `EventBus#send(String address,JsonObject message, Handler<Message<JsonObject>>)` is now `EventBus#send(String address, JsonObject message, AsyncResultHandler<Message<JsonObject>>)` or, easier to read and to write: `send(address,message, result -> {})`