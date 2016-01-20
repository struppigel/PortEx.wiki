A map of the StringFileInfo strings can be retrieved as follows:

```
List<VersionInfo> info = VersionInfo.parseFromResources(file);
for(VersionInfo i : info) {
    Map<String, String> strings = i.getVersionStrings();
    for (Map.Entry<String,String> entry : strings.entrySet()) {
        System.out.print(entry.getKey() + ": ");
        System.out.println(entry.getValue());
    }
}
```