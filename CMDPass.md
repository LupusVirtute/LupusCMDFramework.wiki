This annotation passes execution to another class that handles things it's way
`@CMDPass("path.to.command.class")`  
Path to command class is relative to plugin main class package   

  
**WARNING** You can create infinite loops that will surely crash the server during initialization
  
Given the following project structure  
  
![image](https://user-images.githubusercontent.com/44524396/188326555-8eded757-3778-404d-b416-7ce323abddde.png)
  
Usage:
```kotlin
package com.lupus.tester.commands

class TestCMD {
    @CMDPass("commands.AnotherTestingCMD")
    fun run(ex: CommandSender, value: Int) {
    }
}
```

```kotlin
package com.lupus.tester.commands

class AnotherTestingCMD(val previousValue: Int) {

    fun run(player: Player, a: Int): String {
        return "Your numbers were $a and $previousValue"
    }
}
```
  
Gives following output  


![2022-09-04 19-40-50](https://user-images.githubusercontent.com/44524396/188327050-fb723777-108a-4d00-8199-4e69604d13fc.gif)

You could also add `@Continuous` annotation in `AnotherTestingCMD` class for the simpler every subcommand will apply `/test run 10 run 100`