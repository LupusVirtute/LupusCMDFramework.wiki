This annotation serves you well if you don't really want any Superior Command that means the Class command name is entirely missed and it registers individual methods as commands  
  
  
Example:
```kotlin
@Continuous
class MiscCMD {
    fun killx(executor: Player, toBeKilled: Player): String {
        return "lol JK"
    }
    fun godmode(executor: Player): String {
        return "<yellow> You have been granted godmode"
    }
}
```
Result:  
![/killx and /godmode](https://github.com/LupusVirtute/LupusCMDFramework/blob/main/images/ContinuousCommand.gif)