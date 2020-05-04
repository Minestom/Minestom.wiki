Some things are needed before being able to connect to your Minestom server.

* Initialize the server
* Registering events/commands
* Create a ResponseDataConsumer
* Start the server at the specified port and address

Here is a correct example:

```java
    public static void main(String[] args) {
        // Initialize the server
        MinecraftServer minecraftServer = MinecraftServer.init();

        // Used to register events
        PlayerInit.init();

        // Create the ResponseDataConsumer and start the server
        minecraftServer.start("localhost", 55555, (playerConnection, responseData) -> {
            responseData.setName("1.15.2");
            responseData.setProtocol(578);
            responseData.setMaxPlayer(100);
            responseData.setOnline(MinecraftServer.getConnectionManager().getOnlinePlayers().size());
            responseData.setDescription("Test Minestom server");
            responseData.setFavicon("data:image/png;base64,<data>");
        });
    }
```

However even after those steps, you will not be able to connect, what we miss here is an instance (the world)

_Please check the [instances](https://github.com/Minestom/Minestom/wiki/Instances) and [events](https://github.com/Minestom/Minestom/wiki/Events) pages if you have any question of how to create/listen to one_

```java
player.addEventCallback(PlayerLoginEvent.class, event -> {
   event.setSpawningInstance(YOUR_SPAWNING_INSTANCE);
});
```