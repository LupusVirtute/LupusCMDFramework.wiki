Initializing command scanner is pretty easy  

```kotlin
package com.lupus.tester

import org.bukkit.plugin.java.JavaPlugin
import org.lupus.commands.core.scanner.Scanner

class YourPlugin : JavaPlugin() {
    override fun onEnable() {
        val scan = Scanner(this)
        scan.scan("com.lupus.tester.commands")
    }
}
```
This is my folder structure 

![image](https://user-images.githubusercontent.com/44524396/199980972-c7cc4b63-f0bd-4f35-87d3-7c0391468b2b.png)  
This folder structure is being used in my testing plugin that is creating majority of these tutorials 😄  
Every class in the com.lupus.tester.commands package will get registered as a command  
There are 2 additional optional values you can add you can change naming schema for the command and change permissionPrefix for commands