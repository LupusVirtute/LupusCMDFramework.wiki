You can add your own arguments you just need to inherit from ArgumentType class  
here is an example of the properly implemented ArgumentType  
```kotlin
object WorldType : ArgumentType(WorldType::class.java) {
	override fun conversion(sender: CommandSender, vararg input: String): Any? {
		return Bukkit.getWorld(input[0])
	}

	override fun autoComplete(sender: CommandSender, vararg input: String): MutableList<String> {
		return Bukkit
			.getWorlds()
			.map {
				it.name
			}
			.toMutableList()
	}
}
```

You also would need to register it you can use the function in `ArgumentTypeList.register(type: ArgumentType)`   
**Register before your command registration or scan**  


## Currently Implemented Types
https://github.com/LupusVirtute/LupusCMDFramework/wiki/Current-Types-List