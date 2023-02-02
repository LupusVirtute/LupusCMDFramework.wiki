# Reloading I18n
To reload I18n you must use `I18n.resetPlugin(myPlugin)`

# Example:
My command:  
```kotlin
class TestCMD {
    @NamedDependency
    lateinit var myPlugin: JavaPlugin
        private set

    fun reloadI18n(ex: Player): String {
        I18n.resetPlugin(myPlugin)
        return "<i18n-reloaded>"
    }
}
```
My Plugin class:  
```kotlin
class YourPlugin : JavaPlugin() {

    override fun onEnable() {

        Scanner.initPluginI18n(this) // You just initialize I18n support for the plugin you need to enable it otherwise you don't get i18n support
        Scanner.initPluginTabComplete(this) // Enable tab completion

        NamedDependencyInjectorMap.addDependencies(this, hashMapOf(
            "myPlugin" to this
        ))

        val commands = listOf(
            ClazzScanner(this, "com.lupus.tester.commands").scan(TestCMD::class.java),
        )

        Scanner.registerCommands(this, commands.filterNotNull())

    }
}
```
With this code i can reset my commands and load them from my plugin folder   
![image](https://user-images.githubusercontent.com/44524396/216293470-0c1e2aa6-a20b-44ab-9a70-b8b02216aa1c.png)
