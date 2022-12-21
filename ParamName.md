With `ParamName("ParameterName")` you can modify default parameter name  
With the following code you can replace default parameter name and set your own parameter for now they don't work with I18n
```kotlin
@HelpCMD
class TestCMD {
    fun run_s(ex: CommandSender, @ParamName("run_s Value") value: Int) {
    }
    fun run_a(ex: CommandSender, @ParamName("run_a Value") value: Int) {
    }
}
```
The code above creates the following:  

![ezgif-4-8ca7c8d3c4](https://user-images.githubusercontent.com/44524396/199976767-df54f057-a79e-4bb0-ba3e-e1a4f8a11c42.gif)

Notes: 
- It doesnt works well with the @Syntax syntax replaces everything
- Doesn't support I18n