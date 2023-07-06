## Get metadata

```java
JsonObject metadata = LunarDownloader.getMetadata().getAsJsonObject();
```

## Get subVersion

Get the version information

```java
String version = "1.8.9"; // Minecraft version
JsonObject subVersion = LunarDownloader.getSubVersion(version);
```