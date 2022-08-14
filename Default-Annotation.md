# @Default annotation
Default annotation says that this certain function is considered as a default method that means with the following code below:
```kotlin
import org.bukkit.command.CommandSender
import org.lupus.commands.core.annotations.method.Default

class TestCMD {
    @Default
    fun run(ex: CommandSender, value: Int): String {
        return "Yay your number was $value"
    }
}
```
Player doesn't have to type /test run 1
simple /test 1 will execute the command

Results:  
![Animation](https://user-images.githubusercontent.com/44524396/184521964-01f392fe-1df5-4091-82e8-593e0f3e2e98.gif)

