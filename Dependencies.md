Adding Minestom to your java project is really simple, the only thing you need is to add the JitPack repository

```
repositories {
    ...
    maven { url 'http://repo.spongepowered.org/maven' }
    maven { url 'https://libraries.minecraft.net' }
    maven { url 'https://jitpack.io' }
    ...
}
```

And add the wanted Minestom version to your dependencies (https://jitpack.io/#Minestom/Minestom)
```
dependencies {
    compile 'com.github.Minestom:Minestom:COMMIT_NUMBER'
}
```

Warning: Minestom needs Java 11 or newer in order to run