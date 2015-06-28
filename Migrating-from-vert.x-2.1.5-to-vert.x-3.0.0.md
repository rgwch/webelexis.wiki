Since the API changed quite a bit, the migration is not trivial.

Let's begin with the simple stuff:

* `org.vertx.java.core.*`  is now `io.vertx.core.*`
* JsonObject's `putXXX(field)` methods are now `put(field)`
* JsonObject's `getObject(field)` is now `getJsonObject(field)`
* Jsonbject's `getArray(field)` is now `getJsonArray(field)`

Then, go to less trivial stuff:

* `EventBus#registerHandler(address,handler)` is now `EventBus#consumer(address,handler)`
* `EventBus#send(String address,JsonObject message, Handler<Message<JsonObject>>)` is now `EventBus#send(String address, JsonObject message, AsyncResultHandler<Message<JsonObject>>)` or, easier to read and to write: `send(address,message, result -> {})`

Most difficult (in my opinion): The changes the EventBus bridge. It's not quite documented, and it changed a lot.

Here is my setup in 2.1.7:

    final JsonObject bridgeCfg = rootConfig.getObject("bridge");
      HttpServer http = vertx.createHttpServer().setCompressionSupported(true);
        if (bridgeCfg.getBoolean("ssl", true)) {
	    String keystorePath = bridgeCfg.getString("keystore", System.getProperty("user.home")
						+ "/.jkeys/keystore.jks");
	    http.setSSL(true).setKeyStorePath(keystorePath).setKeyStorePassword(
						bridgeCfg.getString("keystore-pwd"));
        }
      http.requestHandler(new HTTPHandler(bridgeCfg, eb));
      SockJSServer sock = vertx.createSockJSServer(http);
      sock.bridge(new JsonObject().putString("prefix", "/eventbus"), bridgeCfg.getArray("inOK"),
					bridgeCfg.getArray("outOK"));
      http.listen(bridgeCfg.getInteger("port"));