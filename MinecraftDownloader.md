> This feature is under development

### Get launcher meta

```java
JsonObject metadata = MinecraftDownloader.getLauncherMeta();
// Request to https://launchermeta.mojang.com/mc/game/version_manifest_v2.json
```

### Get version json

```java
String version = "1.8.9"; // Minecraft version, e.g 1.8.9, 1.12.2, 1.20
JsonObject versionJson = MinecraftDownloader.getVersionJson(version);
```