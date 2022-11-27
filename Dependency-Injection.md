From 0.7.15 You can use dependency injector in class by using `@Dependency` and  
setting private setter you can get dependency injection working
This example command:
```kotlin
class TestCMD {
    @Dependency
    lateinit var myPlugin: YourPlugin
        private set

    @Dependency
    lateinit var something: Server
        private set // You need to set private set otherwise kotlin will generate setter methods and framework will mistakenly take it as a command

    fun b(ex: CommandSender): String {
        return "my plugin name is ${myPlugin.name}"
    }
}
```
With this initialization in onEnable Function in your plugin
```kotlin
        DependencyInjectorMap.addDependencies(this, hashMapOf(
                Server::class.java to Bukkit.getServer(),
                YourPlugin::class.java to this
            )
        ) // This is dependency injector class adder you can add your custom classes to inject
       // With this injector we are injecting bukkit server and this plugin 

        Scanner.initPluginI18n(this) // You just initialize I18n support for the plugin you need to enable it otherwise you don't get i18n support
        Scanner.initPluginTabComplete(this) // Enable tab completion



        val commands = listOf(
            ClazzScanner(this, "com.lupus.commands").scan(TestCMD::class.java),
        )

        Scanner.registerCommands(this, commands.filterNotNull())
```

Produces following result:  
![ezgif-5-fb23de199f](https://user-images.githubusercontent.com/44524396/200037856-807be341-c781-45b1-a559-8f8243532cd2.gif)  
  
My plugin.yml looks like this:  
![image](https://user-images.githubusercontent.com/44524396/200073609-53e69208-4733-4f84-b075-7d8469540c78.png)

