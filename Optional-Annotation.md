# Optional annotation
Let's say you want to give player default choices when he's lazy but don't really know how  
Optional annotation is just for that without it you wouldn't be able to set default optional values for arguments but keep in mind that their values must be valid at compile time  
**MAKE OPTIONAL ARGUMENTS FROM THE END NOT IN THE MIDDLE OF PARAMS AND CERTAINLY DON'T PUT IT ON SENDER**
```kotlin
import org.bukkit.command.CommandSender
import org.lupus.commands.core.annotations.parameters.Optional

class TestCMD {
    fun run(ex: CommandSender, @Optional("69") value: Int): String {
        return "Yay your number was $value"
    }
}
```
Results In:  
![Animation](https://user-images.githubusercontent.com/44524396/184522107-fbec12c2-c9b8-4f96-b2a8-006b81aa8825.gif)
