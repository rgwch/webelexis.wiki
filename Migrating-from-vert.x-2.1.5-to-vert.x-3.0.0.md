Since the API changed quite a bit, the migration is not trivial.

Let's begin with the simple stuff:

* __org.vertx.java.core.*__  is now __io.vertx.core.*__
* JsonObject's __putXXX(field)__ methods are now __put(field)__
* JsonObject's __getObject(field)__ is now __getJsonObject(field)__
* Jsonbject's __getArray(field)__ is now __getJsonArray(field)__

Then, go to less trivial stuff:

* __EventBus#registerHandler(address,handler)__ is now __EventBus#consumer(address,handler)__
* __EventBus#send(String address,JsonObject message, Handler<Message<JsonObject>>)__ is now __EventBus#send(String address, JsonObject message, AsyncResultHandler<Message<JsonObject>>)__ or, easier to read and to write: __send(address,message, result -> {})__