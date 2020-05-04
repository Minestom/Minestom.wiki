Minestom allows you to specify your own way of managing/creating/removing persistent data. The storage manager can be accessed as such:
```java
StorageManager storageManager = MinecraftServer.getStorageManager();
```
You can and should define the StorageSystem (it defines how data is accessed, can be by using your OS file system or an external database for example)
```java
// FileStorageSystem is the default system and uses your OS files to store data
// WARNING: The storage system shouldn't be changed multiple times
storageManager.defineStorageSystem(FileStorageSystem::new);
```
You can easily create your own by implementing the StorageSystem interface.