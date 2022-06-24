![](https://imgur.com/R4TxkMb.jpg)
Several types of resources exist in JMod, each represented by 1 respective entity. Each entity holds an abstract amount of resource, usually 100, which can be depleted by other entities.

Resources are consumed by entities to function, used to build, craft or upgrade; some also have their own functionality.

INTERNAL NAME REFERENCE FOR SERVER DEVELOPERS TO USE WITH JMOD_CONFIG.TXT: https://github.com/Jackarunda/gmod/blob/master/lua/autorun/jmod_init.lua#L11

# Resource Types

### Advanced Parts
Advanced Parts are a type of crafting resource for various objects. It is less common, coming in boxes of 20 instead of 100. It is also used to upgrade devices.

### Advanced Textiles
Advanced Textiles are a type of crafting resource primarily used for armor crafting. Like Adv. Parts, these comes in boxes of 20.

### Ammo
Ammo boxes are used by Sentries to fire at things. They can also replenish one magazine's worth of ammo at the cost of 30 rounds for any player weapon via the ALT+E key combo unless your weapon has been blacklisted from doing such. Ask a server owner/dev about that.
Ammo can be crafted with Parts, Propellant, and Explosives.

### Antimatter
Antimatter is a rare and volatile type of resource used solely for crafting Micro Black Hole generators. It will easily explode when dropped. 

Restricted resources like Antimatter have to be delivered to an Aid Station before you can request it - in practice, this means you will have to wait ~10 minutes after first requesting it.

### Chemicals
Chemicals are a type of crafting resource for various objects, with no special use currently.

### Explosives
Explosives are used as crafting resources for explosives like Landmines and Detpacks. The crate is volatile and will explode when destroyed.

### Fissile Material
Fissile Material is a rare resource used in the crafting of Nuclear Bombs.

Restricted resources like Fissile Material have to be delivered to an Aid Station before you can request it - in practice, this means you will have to wait ~10 minutes after first requesting it.

### Fuel
Fuel is a type of crafting resource for various objects, with no special use currently.

### Gas
Gas is a type of crafting resource for various objects, and is also consumed by the Workbench for crafting.

### Medical Supplies
Medical supplies are used by Medbays to heal players, and used to craft Medkits. It can be crafted with Adv. Textiles, Chemicals, Adv. Parts and Parts.

### Munitions
Munition is a type of resource used by Sentries firing grenades. It can be crafted with Parts, Propellant and Explosives. 
Munitions can also resupply weapons such as grenade launchers, rocket launchers, and other weapons that are on a munitions-only list in the config. Again, server owners/devs are typically keepers of such information.

### Parts
Parts are the most commonly used resource. It can be used to repair broken devices, craft various things, and upgrade devices.

### Power
Power is used as an energy source for various devices, including Medbays, Aid Radios and Sentries. It is also used in crafting.

### Propellant
Propellant is a crafting resource primarily used for making Ammo and Munitions.

### Rations
Rations are a form of edible resource, represented by Nutrient Boxes. Eating rations grants you very slow health regen, but eating regularly also increases your maximum health.

### Ores
Ores are unrefined resources that can be dug up from the ground, and can be turned into ingots via a refiner (coming in Economy Pt. 2).
Resources such as iron, aluminum, uranium, and copper can be found as ore.

### Ingots
Ingots are refined ready-to-use resources, things like steel, aluminum, copper, and gold can be found as ingots, or refined into from their respective ores.

### Wood
This little box made of wood, containing wood, can help you build the tree fort you've always wanted.

### Glass
Glass can either be used for the beautiful stained glass of your cathedral, or cemented into the top of your concrete wall to stop intruders.

### Ceramic
Ceramics are very useful for creating planting pot helmets, or for creating a statue of yourself

### Plastic
Ever wanted to fill an ocean and kill all aquatic wildlife with pure industrial greed? Now you can, with this block of BPA-Free plastic.

# Using Resources
![](https://imgur.com/gbXutKf.jpg)
Resource boxes can be picked up with the Use key (E). For consuming the resource (Rations and Ammo), hold the Walk key while pressing Use (ALT+E).

To use a resource on an object, simply bump the box into the object while holding it. The result will change depending on what entity and resource were used.

When using resource to craft with the Build Kit or Workbench, put the boxes nearby and they will be detected and consumed automatically.

**Resource Crates** can store large amounts of one type of resource. Simply bump the boxes into it, and press Use (E) to retrieve them.