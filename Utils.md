## ZipUtils

### unZip

```java
// unZip(File input, File outputDir);
unZip(new File("path/to/zipFile.zip"), new File("path/to/outputDir"));
```

## StringUtils

### count

count how many times does a character appear within a string

return: Integer

```java
// StringUtils.count(String input, char target);
String s = "abc-abc 123456";
int c = StringUtils.count(s, 'a'); // c == 2
```

## HttpUtils

### httpClient

The instance of OkHttpClient