### In your own addon, you can add new armor to the JMod armor table using the following method:

```
JMod.AdditionalArmorTable = {

["my new piece"] = {
        PrintName = "My New Piece",
	mdl="gewhr",
	def=5,
	dur=10,
	ang=Angle(0,0,0),
	pos=Vector(1,2,3),
	--etc
},
--rinse and repeat from this point; separate all tables except for the last one with a comma.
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
# Gas- or toxic-particle- based weapons
If you're trying to get your bioweapons from your addon to work properly with jmod's gasmasks or suits, you can use the shared convenience functions:
```
local FaceProtection, SkinProtection = JMod_GetArmorBiologicalResistance(ply, typ)
```
which takes a player and the type of resistance you're trying to gauge. The only supported types are DMG_NERVEGAS and DMG_RADIATION. JMod's default armors assume that DMG_RADIATION is some kind of particulate-based toxin, like radioactive fallout or virus particles, whereas DMG_NERVEGAS is a molecular vapor. The function returns FaceProtection and SkinProtection as a tuple, where 0 is no protection and 1 is perfect protection for each.
Likewise, you can easily deplete the armor's chemical charge (like for gasmasks, respirators and simple hazmat suits) by calling:
```
JMod_DepleteArmorChemicalCharge(ply, amt)
```
Keep in mind that the amt should generally be a very small amount, like `.02`. Most the JMod chemical air filters only have a chem charge on the order of a dozen or so.