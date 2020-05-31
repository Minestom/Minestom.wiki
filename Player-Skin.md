There are three ways of defining a player skin:
* Setting your player UUID (see [here](https://github.com/Minestom/Minestom/wiki/Player-UUID)) to their mojang UUID, clients by default retrieve skin based on this value
* Changing it in the PlayerSkinInitEvent event
* Using the method Player#setSkin(PlayerSkin)

# How to retrieve skin data from Mojang
Most of what I will say is described here: https://wiki.vg/Mojang_API#Username_-.3E_UUID_at_time

You firstly need to get your Mojang UUID, which can be done by a request based on your username:
```
 GET https://api.mojang.com/users/profiles/minecraft/<username>?at=<timestamp>
```
Then, after getting your UUID:
```
 GET https://sessionserver.mojang.com/session/minecraft/profile/<uuid>?unsigned=false
```
You'll get here both the texture value and the signature. Those values are used to create a PlayerSkin.

## PlayerSkinInitEvent
The event is called at the player connection and is used to define the skin to send to the player the first time.
It is as simple as
```java
player.addEventCallback(PlayerSkinInitEvent.class, event -> {
   PlayerSkin skin = new PlayerSkin(textureValue, signature);
   event.setSkin(skin);
});
```

## Player#setSkin
Not much to say here
```java
PlayerSkin skin = new PlayerSkin(textureValue, signature);
player.setSkin(skin);
```