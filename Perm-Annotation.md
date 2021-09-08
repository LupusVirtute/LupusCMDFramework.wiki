You want to create your own permission? Okay no problem just use this annotation and it will erase all auto generated permissions and use the one you provided if you want to set specific permission for the specific method you need to use both Perm modifier on Class and method because superior command (Class) will be asked about it's permission when the permission assembly happens  
Example:
```kotlin
@Perm("some.random.perm")
class MiscCMD {
    @Perm("killz")
    fun killx(executor: Player, toBeKilled: Player): String {
        return "lol JK"
    }
    fun godmode(executor: Player): String {
        return "<yellow> You have been granted godmode"
    }
}
```
This will give prefix permission of `some.random.perm` for every command inside the class killx function will have permission `some.random.perm.killz` and godmode function will have `some.random.perm.godmode`