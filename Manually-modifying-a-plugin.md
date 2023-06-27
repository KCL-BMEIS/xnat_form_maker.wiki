XNAT uses Apache Velocity HTML templating to generate the screens. To customise the generated plugin, you can edit the screens:

`./plugins/[PLUGIN NAME]/src/main/resources/META-INF/resources/templates/screens/`

*Macros* are contained in the file:

`./plugins/[PLUGIN NAME]/src/main/resources/META-INF/resources/templates/macros/[PLUGIN NAME]Macros.vm`

And javascript is contained in:

`./plugins/[PLUGIN NAME]/src/main/resources/META-INF/resources/scripts/`

When you have made changes you must rebuild the plugin:

```
cd ./plugins/[PLUGIN NAME]
./gradlew clean jar
```