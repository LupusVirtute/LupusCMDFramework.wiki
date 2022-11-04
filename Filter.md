Filter annotation is filtering the tab completion output  
Given the following cmd:
```kotlin
class TestCMD {
    @Filter("twoModulo")
    fun run_b(ex: CommandSender, value: Int) {
    }
    fun run_a(ex: CommandSender, value: Int) {
    }
}
```

And module:
```kotlin
object TwoModulo : FilterFun() {
	override fun filterTabComplete(
		sender: CommandSender,
		commandLupi: CommandLupi,
		argType: ArgumentType,
		tabCompleteResult: MutableList<String>
	): MutableList<String> {
		if (!argType.isTheArgumentOfThisType(Int::class.java))
			return tabCompleteResult
		return tabCompleteResult.filter { it.toInt() % 2 == 0 }.toMutableList()
	}
}
```
initialized in `onEnable()` method
```kotlin
    override fun onEnable() {
        FilterManager["twoModulo"] = TwoModulo // here

        Scanner.initPluginI18n(this) // You just initialize I18n support for the plugin you need to enable it otherwise you don't get i18n support
        Scanner.initPluginTabComplete(this) // Enable tab completion

        val commands = listOf(
            ClazzScanner(this, "com.lupus.commands").scan(TestCMD::class.java),
        )

        Scanner.registerCommands(this, commands.filterNotNull()) // Register commands faster scanner see https://github.com/LupusVirtute/LupusCMDFramework/wiki/Starting-Out---Initializing-Commands-by-class

    }
```
  
Gives the following output:  
![ezgif-5-563c1d8e6f](https://user-images.githubusercontent.com/44524396/200016777-02f05874-b2a6-410d-a778-e5551b7bd52d.gif)
