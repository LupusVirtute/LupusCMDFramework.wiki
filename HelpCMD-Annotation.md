Writing help commands is really tedious no more just use this one annotation and you're done for the rest of your command writing
```kotlin
@HelpCMD
class MiscCMD {
    fun killx(executor: Player, toBeKilled: Player): String {
        return "lol JK"
    }
    fun godmode(executor: Player): String {
        return "<yellow> You have been granted godmode"
    }
}
```
Output:
![/misc help command](https://github.com/LupusVirtute/LupusCMDFramework/blob/main/images/MiscHelp.gif)