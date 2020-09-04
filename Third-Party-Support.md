### In your own addon, you can add new armor to the JMod armor table using the following method:

```
JMod_AdditionalArmorTable = JMod_AdditionalArmorTable or {}

JMod_AdditionalArmorTable["my new piece"] = {
	mdl="gewhr",
	def=5,
	dur=10,
	ang=Angle(0,0,0),
	pos=Vector(1,2,3),
	--etc
}
```

Place this in any SHARED file that runs before InitPostEntity (autorun works well) and its contents will be merged with the default jmod armor table.
It is recommended that you look at the [jmod armor table](https://github.com/Jackarunda/gmod/blob/master/lua/jmod/sh_armor.lua) to know how to construct the data for an armor piece.