This annotation will basically not generate any command permissions every player will have access to this command
Example:
```kotlin
@NoPerm
class MiscCMD {
    fun killx(executor: Player, toBeKilled: Player): String {
        return "lol JK"
    }
    fun godmode(executor: Player): String {
        return "<yellow> You have been granted godmode"
    }
}
```
Code that was presented will create one superior command that will have no permissions going further down methods killx and godmode won't have any permissions and everyone will be able to execute them