It is much more quicker to initialize by classes still you can do it  
All you need to do is to Initialize properly ClazzScanner Class Instance  
Following code is representing example initialization via class Scanner
```kotlin
Scanner.initPluginI18n(plugin) // You just initialize I18n support for the plugin you need to enable it otherwise you don't get i18n support
Scanner.initPluginTabComplete(plugin) // Enable tab completion

val commands = listOf(
  ClazzScanner(plugin, packageName).scan(YourClass::class.java),
)

Scanner.registerCommands(plugin, commands.filterNotNull())

```
  
This is much faster method from quick testing done it is 5x faster because of the scanner not trying to get out information about classes in given package so it simplifies a lot of things you could also do this async but this would allow players to join whilst commands are not initialized