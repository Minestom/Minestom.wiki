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

## Storage folder
Storage folders are a way to separate your data in multiple categories. There are created/retrieved by calling:
```java
StorageFolder storageFolder = storageManager.getFolder(YOUR_FOLDER_PATH);
```
You can then write/read anything from it as long as you know the key
```java
byte[] data;
...
storageFolder.set("test", data);
data = storageFolder.get("test");
```