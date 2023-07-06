Are you looking for getSubVersion? This feature is in the page [Metadata](https://github.com/cubewhy/LauncherLib/wiki/Metadata)

## Get support versions

Get a list of version string

```java
List<String> supportVersions = LunarDownloader.getSupportVersions();
// {"1.8.9", "1.7.10", ...} e.g
```

## Get version JSON

Get information about lunar artifacts

```java
String version = "1.8.9"; // Minecraft Version
String branch = "master"; // LunarClient branch (You only can visit the master branch)
String module = "lunar"; // LunarClient addon (e.g lunar, neu, sodium)
JsonObject versionJson = LunarDownloader.getVersionJson(version, branch, module);
```

## Get support modules (addons)

Get a list of modules' name

```java
String version = "1.8.9"; // Minecraft Version
List<String> supportModules = LunarDownloader.getSupportModules(version); // return a list of module ids, e.g {"lunar", "neu"}
```

## Artifacts

### Get artifacts dict

```java
String version = "1.8.9"; // Minecraft Version
String branch = "master"; // LunarClient branch (You only can visit the master branch)
String module = "lunar"; // LunarClient addon (e.g lunar, neu, sodium)
JsonObject artifacts = LunarDownloader.getLunarArtifacts(version, branch, module);
// JSON like {"artifact-fileName": "downloadUrl"}
```

### Download artifacts

```java
String version = "1.8.9"; // Minecraft Version
String branch = "master"; // LunarClient branch (You only can visit the master branch)
String module = "lunar"; // LunarClient addon (e.g lunar, neu, sodium)
JsonObject artifacts = LunarDownloader.getLunarArtifacts(version, branch, module);
LunarDownloader.downloadLunarArtifacts(LunarDir.lunardir + "/your-own-launcher", artifacts) // Download artifacts into ~/.lunarclient/your-own-launcher
```