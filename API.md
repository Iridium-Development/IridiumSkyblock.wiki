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

To access the IridiumSkyblock API please use the IridiumSkyblockAPI class here https://github.com/Iridium-Development/IridiumSkyblock/blob/master/src/main/java/com/iridium/iridiumskyblock/api/IridiumSkyblockAPI.java

# How to register my own Island Permission

***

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

# How to get if a permission is allowed for a user
***

```java
/**
This is getting the permission object assosiated with the Key "myPermission" This is the key you created yourself in the example above
*/
Optional<Permission> permission = IridiumSkyblockAPI.getInstance().getPermission("myPermission");

/**
Here we are getting if the user has access to this permission
The island we are parsing though is the island we are testing if they have this permission
The second is the user object
Next is the Permission object we got above
And finally we have the Permission Key

This will return if they player has access to break blocks taking if the user is bypassed into account
*/
boolean hasPermission = IridiumSkyblockAPI.getInstance().getIslandPermission(island, user, permission.get(), "myPermission");

/**
If you are not getting a permission you created yourself you can get if a user has access using the following, In this example we are getting if the user has access to break blocks, You can see a list of acceptable PermissionTypes here https://github.com/Iridium-Development/IridiumSkyblock/blob/master/src/main/java/com/iridium/iridiumskyblock/PermissionType.java
*/

boolean canBreakBlocks = IridiumSkyblockAPI.getInstance().getIslandPermission(island, user, PermissionType.BLOCK_BREAK);

```