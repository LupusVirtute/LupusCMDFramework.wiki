You can also use I18n in commands  


# Recommended way to use i18n

```kotlin
class SomeCMD {
  fun test(player: Player): I18nMessage{
    val message = I18nMessage(yourPlugin, "path-to-i18n-message", arrayOf(
       Placeholder.parsed("key", "value")
    ))
    return message
  }
}
```
where key is `<key>` inside your message  
for following properties file:

```properties
path-to-i18n-message=Your key is: <key>
```
This outputs to player following:
`Your key is: value`

# Other ways not recommended

Look at the following example:
```kotlin
class SomeCMD {
  fun test(player: Player): String {
    return "<path-to-i18n-message>"
  }
}
```
It will use i18n message you can also write it as such:

```kotlin
class SomeCMD {
  fun test(player: Player): Component {
    val message = I18nMessage(yourPlugin, "path-to-i18n-message")
    return message.getI18nResponse()
  }
}
```

There are a few methods on returning i18n in command there are a few of them:

### Simplest string
```kotlin
class SomeCMD {
  fun test(player: Player): String {
    return "<path-to-i18n-message>"
  }
}
```

### Simplest array
```kotlin
class SomeCMD {
  fun test(player: Player): Array<String> {
    return arrayOf("<path-to-i18n-message>", 
"placeholder-key-1", "placeholder-value-1", 
"placeholder-key-2", "placeholder-value-2",
// ...
"placeholder-key-n", "placeholder-value-n")
  }
}
```
`placeholder-key-1` and `placeholder-value-1` corresponds to the placeholder replacement it is being translated to array of:

```kotlin
Placeholder.parsed("placeholder-key-1", "placeholder-value-1")
Placeholder.parsed("placeholder-key-2", "placeholder-value-2")
// ...
Placeholder.parsed("placeholder-key-n", "placeholder-value-n")
```

### Simply using i18n Message

```kotlin
class SomeCMD {
  fun test(player: Player): I18nMessage{
    val message = I18nMessage(yourPlugin, "path-to-i18n-message")
    return message
  }
}
```

### If you want to return nothing to player just use `Component.empty()`
Since 0.7.20 you can use Component.empty() for the framework to ignore response to the player
```kotlin
class SomeCMD {
  fun test(player: Player): Component {
    return Component.empty()
  }
}
```