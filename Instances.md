Instances are what replace "world" from Minecraft vanilla, those are lightweight and should offer similar properties

They can be accessed by using the InstanceManager or by getting an entity instance
```java
InstanceManager instanceManager = MinecraftServer.getInstanceManager()
// Or
Entity#getInstance
```

There are two kinds of instance: InstanceContainer and SharedInstance

An InstanceContainer contains both chunks and entities, a SharedInstance needs to share chunks with its container.

You can create an InstanceContainer by calling:
```java
InstanceContainer instanceContainer = instanceManager.createInstanceContainer();
```
And a SharedInstance using:
```java
SharedInstance sharedInstance = instanceManager.createSharedInstance(instanceContainer);
```

Instances do need to have a ChunkGenerator specified, without it no chunk can be generated. (check [here](https://github.com/Minestom/Minestom/wiki/Chunk-generator) to make your own)
```java
instance.setChunkGenerator(YOUR_GENERATOR);
```

It is also important to notice that, by default, the chunks of the instance are only stored in memory. In order to have them stored in a persistent way you need to specify a "StorageFolder" and to save regularly manually.

Check [here](https://github.com/Minestom/Minestom/wiki/Storage) if you want more information about storage (do not forget to define a StorageSystem beforehand)

```java
// Here is how to create an instance having a storage folder
StorageFolder storageFolder = MinecraftServer.getStorageManager().getFolder("chunk_data");
InstanceContainer instanceContainer = instanceManager.createInstanceContainer(storageFolder);
// Save all chunks to files, you can specify a callback in order to know when the saving is done
instanceContainer.saveChunksToFolder();
```