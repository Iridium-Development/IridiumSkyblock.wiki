```xml
<repository>
    <id>savagelabs</id>
    <url>https://nexus.savagelabs.net/repository/maven-releases/</url>
</repository>
```
```xml
<dependency>
    <groupId>com.iridium</groupId>
    <artifactId>IridiumColorAPI</artifactId>
    <version>LATEST</version>
</dependency>
```

To access the IridiumSkyblock API please use the [IridiumSkyblockAPI](https://github.com/Iridium-Development/IridiumSkyblock/blob/master/plugin/src/main/java/com/iridium/iridiumskyblock/api/IridiumSkyblockAPI.java) class

How to register my own Island Permission
```java
// Create the Permission Object with an Item which will be displayed in the GUI and the lowest rank that can use it.
Permission myPermission = new Permission(
            new Item(XMaterial.BEDROCK, 1, 1, "&bMy Custom permission", Arrays.asList(
                    "&7My Custom Permission added though the IridiumSkyblock API.",
                    "", "&b&lPermission",
                    "%permission%")
            ), IslandRank.MEMBER
    );
```