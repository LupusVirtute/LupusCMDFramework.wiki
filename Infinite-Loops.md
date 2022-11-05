Following code will create infinite loop:  
```kotlin
class TestCMD {
    @CMDPass("TestCMD")
    fun b(ex: CommandSender, input: String): String {
        return "i am king"
    }
}
```
It is best to avoid that kind of thing for time sake this framework prebuilts all possible paths and this creates infinite path and you just break this plugin i guess so i just disallowed it with custom error   
![image](https://user-images.githubusercontent.com/44524396/200097857-739aaeaf-c153-4e6e-9a7d-3442c7f0f5b6.png)
