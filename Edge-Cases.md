So given this willy wonka of the code:   
```kotlin
class TestCMD {
    @CMDPass("OtherCMD")
    fun b(ex: CommandSender, input: String): String {
        return "i am king of $input"
    }

    class SomeOtherCMD {
        fun c(ex: CommandSender): String {
            return "Hello world"
        }
    }
}
```
With OtherCMD being like that:  
```kotlin
class OtherCMD(val input: String) {
	fun a(ex: CommandSender): String {
		return input
	}
	class AnotherCMD(val input: String) {
		fun b(ex: CommandSender): String {
			return input
		}
	}
}
```
it will just work and create commands with endpoints like:
```
/test someother c => returns "Hello world"
/test b someValue => returns "i am king of someValue" # Apperantly default method activates when no further subCommand was provided
/test b someValue other a => returns "someValue"
/test b someValue other another b => returns "someValue"
```
It all apparently works it's ugly but that's okay you can also create infinite loops more about in infinite loops