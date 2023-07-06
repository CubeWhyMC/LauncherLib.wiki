## JavaAgent

### Create a instance

```java
JavaAgent agent = new JavaAgent(<agentPath: String>, [args: String]);
```

### Get JVM args

```java
String arg = agent.getJvmArgs(); // -javaagent:agentPath[=agentArgs]
```