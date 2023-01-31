# Description
Available since version 0.8.0  
  
WildCard works only with parameter canBeWildcard in `ArgumentType` is true  
  
It gives option for player to execute command several times(it only executes method several it doesn't repeat command) for all elements of list given by `wildcard` function
  
# Example  
Given following commands:  
```kotlin
package com.lupus.tester.commands

import org.bukkit.World
import org.bukkit.entity.Player
import org.lupus.commands.core.annotations.parameters.WildCard

class TestCMD {
    fun b(ex: Player, @WildCard c: World, b: World): String {
        return "World: ${c.name}\nNormal World: ${b.name}"
    }
}
```
  
Output will be:  

![cmd-wildcard](https://user-images.githubusercontent.com/44524396/215787518-7d4ca1b9-d236-462c-b5bb-445f844f1867.gif)
# Current types supported by wildcard
- OfflinePlayer
- Player
- JavaPlugin
- World
