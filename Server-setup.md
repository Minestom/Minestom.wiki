Some things are needed before being able to connect to your Minestom server.

* Initialize the server
* Registering events/commands
* Optional: create a ResponseDataConsumer (can be specified in the start() method)
* Start the server at the specified port and address

Here is a correct example:

```java
    public static void main(String[] args) {
        // Initialize the server
        MinecraftServer minecraftServer = MinecraftServer.init();

        // REGISTER EVENTS (set spawn instance, teleport player at spawn)

        // Start the server
        minecraftServer.start("localhost", 55555);
    }
```

However even after those steps, you will not be able to connect, what we miss here is an instance (the world)

_Please check the [instances](https://github.com/Minestom/Minestom/wiki/Instances) and [events](https://github.com/Minestom/Minestom/wiki/Events) pages if you have any question of how to create/listen to one_

```java
player.addEventCallback(PlayerLoginEvent.class, event -> {
   event.setSpawningInstance(YOUR_SPAWNING_INSTANCE);
});
```