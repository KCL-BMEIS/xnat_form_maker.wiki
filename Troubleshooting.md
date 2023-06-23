## Unable to download gradle

If you are behind a proxy, you have to build the plugin manually. Usually this is performed by the script.

```
cd ./plugins/[plugin name]
./gradlew clean jar -Dhttp.proxyHost=127.0.0.1 -Dhttp.proxyPort=3128 -Dhttps.proxyHost=127.0.0.1 -Dhttps.proxyPort=3129 "-Dhttp.nonProxyHosts=*.nonproxyrepos.com|localhost"
```

Replace 127.0.0.1 and 3128 with your proxy details.

## Grade build fails after rebuilding.

Occasionally the Gradle build fails after making changes to the spreadsheet, even though it is correct. Gradle uses a build cache that may cause conflicts. You can try manually building the plugin, omitting the build cache:

```
cd ./plugins/[plugin name]
./gradlew --no-build-cache clean jar
```

Other solutions include running as root:

```
cd ./plugins/[plugin name]
sudo ./gradlew clean jar
```


Or deleting the gradlew cache directory.


