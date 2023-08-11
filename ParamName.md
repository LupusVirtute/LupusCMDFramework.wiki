With `ParamName("ParameterName")` you can modify default parameter name  
With the following code you can replace default parameter name and set your own parameter  
Since 0.7.15 it supports I18n Use it like that `@ParamName("<path-to-i18n-message>")`   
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
- Since 0.7.15 it supports I18n Use it like that `@ParamName("<path-to-i18n-message>")`   