`@Syntax("Your syntax")`

```kotlin

@HelpCMD
class TestCMD {
    @Syntax("[a]")
    fun run_s(ex: CommandSender, value: Int) {
    }
    @Syntax("[value]")
    fun run_a(ex: CommandSender, value: Int) {
    }
}

```

Produces output:

![syntaxAnnotation](https://user-images.githubusercontent.com/44524396/199774511-a263a404-b9eb-45f8-8371-82ddec51e1fa.gif)  
This syntax basically replaces what there is after sub-command  
Without it you would get normal syntax as you would get with every other command  
Syntax is also supporting I18n tags you can use it like: `Syntax("<path-to-your-i18n-msg>")`
