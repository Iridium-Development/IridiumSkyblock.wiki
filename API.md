# Adding the dependency
## Gradle (Kotlin DSL)
```kotlin
repositories {
    maven("https://nexus.savagelabs.net/repository/maven-releases/")
}

dependencies {
    // Replace this version with the latest one
    compileOnly("com.iridium", "IridiumSkyblock", "LATEST")
}
```

## Maven
```xml
<repository>
    <id>savagelabs</id>
    <url>https://nexus.savagelabs.net/repository/maven-releases/</url>
</repository>
...
<dependency>
    <groupId>com.iridium</groupId>
    <artifactId>IridiumSkyblock</artifactId>
    <version>LATEST</version>
</dependency>
```

To access the IridiumSkyblock API please use the [IridiumSkyblockAPI](https://github.com/Iridium-Development/IridiumSkyblock/blob/master/plugin/src/main/java/com/iridium/iridiumskyblock/api/IridiumSkyblockAPI.java) class

How to register my own Island Permission
```java
/** 
Create the Permission Object
the item parsed in will be the item displayed in the GUI
and the IslandRank is the lowest rank that can use this permission (by default)
*/
Permission myPermission = new Permission(
            new Item(XMaterial.BEDROCK, 1, 1, "&bMy Custom permission", Arrays.asList(
                    "&7My Custom Permission added though the IridiumSkyblock API.",
                    "", "&b&lPermission",
                    "%permission%")
            ), IslandRank.MEMBER
    );

/**
This will register the permission with IridiumSkyblock
The first object we are parsing in is the Permission object we created above
The second is a unique string we use to identify this permission 
*/
IridiumSkyblockAPI.getInstance().addPermission(myPermission, "myPermission");
```

How to get if a permission is allowed for a user
```java
/**
This is getting the permission object assosiated with the Key "blockBreak"
If you are using a permission you created yourself use the key you provided otherwise you can see a list [here](https://github.com/Iridium-Development/IridiumSkyblock/blob/master/plugin/src/main/java/com/iridium/iridiumskyblock/IridiumSkyblock.java#L401)
*/
Optional<Permission> permission = IridiumSkyblockAPI.getInstance().getPermission("blockBreak");

/**
Here we are getting if the user has access to this permission
The island we are parsing though is the island we are testing if they have this permission
The second is the user object
Next is the Permission object we got above
And finally we have the Permission Key

This will return if they player has access to break blocks taking if the user is bypassed into account
*/
boolean canBreakBlocks = IridiumSkyblockAPI.getInstance().getIslandPermission(island, user, permission.get(), "blockBreak");
```