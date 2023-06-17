It is much more quicker to initialize by classes still you can do it  
All you need to do is to Initialize properly ClazzScanner Class Instance  
Following code is representing example initialization via class Scanner
```kotlin
// Better if these two get initialized before commands are because some parts of the commands are using these two modules
// If they're not enabled for plugin they will just throw warnings
Scanner.initPluginI18n(plugin) // You just initialize I18n support for the plugin you need to enable it otherwise you don't get i18n support
Scanner.initPluginTabComplete(plugin) // Enable tab completion
val clazzScanner = ClazzScanner(plugin, packageName)
// packageName - package name where class exists
val commands = listOf(
  clazzScanner.scan(YourClass::class.java),
) // List of scanned classes you need just to add your classes like this one i added to list

Scanner.registerCommands(plugin, commands.filterNotNull()) // We also filtered out the null commands

```
  
This is much faster method from quick testing done it is 5x faster because of the scanner not trying to get out information about classes in given package so it simplifies a lot of things you could also do this async but this would allow players to join whilst commands are not initialized

## Important Note
Since 0.8.8.0 This doesn't bring big performance improvements all command scanning takes less than second on test cases since using ClassGraph library