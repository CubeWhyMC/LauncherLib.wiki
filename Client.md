## Get mainClass

> Default to com.moonsworth.lunar.genesis.Genesis

Get the mainClass of LunarClient

### Get it offline

```java
String mainClass = LunarClient.getMainClass(); // com.moonsworth.lunar.genesis.Genesis (offline)
```

### Get it online

``` java
String version = "1.8.9"; // Minecraft version
String mainClass = LunarClient.getMainClass(version);
```

## Join args

```java
String version = "1.8.9"; // Minecraft version
String module = "lunar"; // addon
String branch = "master"; // LunarClient branch
String baseDir = LunarDir.lunarDir + "/your-own-launcher"; // workingDir | ClassPathDir
MinecraftArgs mcArgs = new MinecraftArgs(<gameDir: String>, <textureDir: String>, <width: Integer>, <height: Integer>, [server: String]);
String java = "java.exe"; // Java exec
String[] jvmArgs = new String[]{"-server"}; // Args for JVM
String[] programArgs = new String[]{"--demo"}; // Args for game
JavaAgent[] agents = new JavaAgent[]{}; // JavaAgents
boolean setupNatives = true; // unzipNatives
String args = LunarClient.getArgs(version, module, branch, baseDir, mcArgs, java, jvmArgs, programArgs, agents, setupNatives);
```