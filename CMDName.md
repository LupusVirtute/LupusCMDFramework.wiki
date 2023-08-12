Annotation CMDName is for defining name for individual commands or for classes

```kotlin
class TestCMD {
    @CMDName("for-sure-not-run-b")
    fun run_b(ex: CommandSender, value: Int) {
    }
    fun run_a(ex: CommandSender, value: Int) {
    }
}
```
Produces the following

![ezgif-5-f04bbe6c40](https://user-images.githubusercontent.com/44524396/200012071-c2d1d8c7-1284-47f9-b729-3d4b86d56f30.gif)  
 
Since 0.8.10 it supports I18n use it like that `@CMDName("<path-to-i18n-message>")`  
NOTE! it only supports default I18N locale 