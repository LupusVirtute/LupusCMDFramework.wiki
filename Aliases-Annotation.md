You want some aliases for your command? No problem you got covered by the aliases annotation
```kotlin
@Aliases("miscellaneous|miscal|somethingsomethinglol")
class MiscCMD {
    fun killx(executor: Player, toBeKilled: Player): String {
        return "lol JK"
    }
    fun godmode(executor: Player): String {
        return "<yellow> You have been granted godmode"
    }
}
```
The above code will produce result with following aliases for Misc command: /miscellaneous /miscal and /somethingsomethinglol
![/misc help command](https://github.com/LupusVirtute/LupusCMDFramework/blob/main/images/Aliases.gif)