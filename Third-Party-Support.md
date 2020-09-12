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

Likewise, you can add a backup repair recipe for your armor piece in your addon if you don't want to add a crafting recipe to the jmod config.

```
JMod_BackupArmorRepairRecipes = JMod_BackupArmorRepairRecipes or {}

JMod_BackupArmorRepairRecipes["My Armor Piece"] = {
    nuts=10,
    bolts=10,
    penises=29857839
}
```
