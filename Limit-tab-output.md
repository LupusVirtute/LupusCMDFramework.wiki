**Avilable from**: 0.8.11.1
Annotation: `@LimitTabOutput(tabLimit = maxAmountOfTabSuggestions)`

Allows for limiting the amount of tab completion so the player wont get overwhelmed by amount of options

For following code:
```kotlin
    fun testLimitingOfOutput(sender: CommandSender, @LimitTabOutput(tabLimit = 1) player: Player): String {
        return "Test"
    }
```

We get following output:
![test-limiting-of-tab-output](https://github.com/user-attachments/assets/afa9ad97-7a69-4c71-9fb6-4b4912be4f06)
