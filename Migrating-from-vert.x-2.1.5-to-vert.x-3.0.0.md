Since the API changed quite a bit, the migration is not trivial.

Let's begin with the simple stuff:

* `org.vertx.java.core.*`  is now `io.vertx.core.*`
* JsonObject's `putXXX(field)` methods are now `put(field)`
* JsonObject's `getObject(field)` is now `getJsonObject(field)`
* Jsonbject's `getArray(field)` is now `getJsonArray(field)`
* `EventBus#registerHandler(address,handler)` is now `EventBus#consumer(address,handler)`

More difficult to change:
* `EventBus#send(String address,JsonObject message, Handler<Message<JsonObject>>)` is now `EventBus#send(String address, JsonObject message, AsyncResultHandler<Message<JsonObject>>)` or, easier to read and to write: `send(address,message, result -> {})`

Most difficult (in my opinion): The changes to the HTTPServer and the EventBus bridge. It's not quite documented, and it changed a lot.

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

This is the same in 3.0.0:

    final JsonObject bridgeCfg = rootConfig.getJsonObject("bridge");
    HttpServerOptions options = new HttpServerOptions().setCompressionSupported(true);
    if (bridgeCfg.getBoolean("ssl", true)) {
      String keystorePath = bridgeCfg.getString("keystore", System.getProperty("user.home")
        + "/.jkeys/keystore.jks");
      JksOptions ksopt = new JksOptions().setPath(keystorePath).setPassword(bridgeCfg.getString("keystore-pwd"));
      options.setSsl(true).setKeyStoreOptions(ksopt);
    }
    HttpServer http = vertx.createHttpServer(options);
    Router router=Router.router(vertx);
    SockJSHandler sock = SockJSHandler.create(vertx);
    BridgeOptions bridgeOptions = new BridgeOptions();
    JsonArray inOk=bridgeCfg.getJsonArray("inOK");
    for(Object jo:inOk){
      bridgeOptions.addInboundPermitted(new PermittedOptions((JsonObject)jo));
    }
    for(Object jo:bridgeCfg.getJsonArray("outOK")){
      bridgeOptions.addOutboundPermitted(new PermittedOptions((JsonObject) jo));
    }
    sock.bridge(bridgeOptions);
    router.route("/eventbus/*").handler(sock);
    HTTPHandler rootHandler=new HTTPHandler(bridgeCfg,vertx.eventBus());
    router.route().handler(routingContext ->{
      rootHandler.handle(routingContext.request());
    });
    http.requestHandler(router::accept).listen(bridgeCfg.getInteger("port"));
