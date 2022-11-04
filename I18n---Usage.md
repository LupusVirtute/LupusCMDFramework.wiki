So it's I18n usage time and it's really easy to do!  
  
You should use I18n by using `I18nMessage(yourPlugin, "path-to-your-msg", optionalPlaceholders)` class  
"path-to-your-msg" corresponds to path to your message in I18n properties file  
Properties file can be localized in your resources folder  
It should look something like this syntax for files is `messages-[language].properties` you can add multiple languages and handle multiple at once  

![image](https://user-images.githubusercontent.com/44524396/199769267-0d5fc65b-4a9b-4f32-8035-4299145ba82f.png)
  
  
You can also delve deep into code documentation and figure your way out with I18n Object but i really don't like using I18n Object so it's all in documentation on how this works

So if you want to use I18nMessage and send messages you can do it in different ways  
### Simplest way with placeholders:
```kotlin
val epochString = Instant.now().epochSecond.toString()
val optionalPlaceholders = arrayOf(
  Placeholder.parsed("seconds",epochString)
)

val message = I18nMessage(yourPLugin, "path-to-your-msg", optionalPlaceholders)
val response: Component = message.getI18nResponse(optionalLocale)
```
### Simplest way without Placeholders: 
```kotlin
val message = I18nMessage(yourPLugin, "path-to-your-msg")
val response: Component = message.getI18nResponse(optionalLocale)
```
It's by default is giving you kyori adventure text components and you can send them or return them in command
You can look up more by reading [kyori adventure documentation](https://docs.adventure.kyori.net) I18n is strongly connected to kyori
