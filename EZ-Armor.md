![](https://imgur.com/yubkec2.jpg)
One of the latest additions to JMod is the reworked armor system (not to be confused with JIDS armor). These armor pieces have many equip regions, have durability and weight, and provide a balanced set of protective gear.

# Usage and Behavior

All armor can be crafted or requested from the Aid Radio. Once it is acquired, hold Walk and Use (ALT+E) to bring up a coloring menu where you can set the armor color before wearing it.

To view or interact with your armor, open the inventory by entering `*inv*` in chat or with console command `jmod_ez_inv`.
This menu shows every armor slot, the currently equipped item, and its durability.

![](https://imgur.com/oHuVfje.png)

Left click a slot to drop the item it belongs to, toggle it, or recharge. Hover your mouse over the icon to see its durability and charge value.

### Toggle
Some items are togglable, which usually temporarily disables part or all of the features of the item. For example, you can toggle NV Goggles to take them off (but still on your head), or toggle Headsets to disable the team chat feature. To do so, simply use the Toggle option in the inventory menu.

Disengaged items will not block or take damage from the slot it no longer has. Some items, like Riot Helmets, have multiple slots and toggling only disables some but not others.

### Weight
Every armor piece has a weight value, which totals up and determines how slow the player walks. The equation for this is `speed_fraction = math.Clamp(1 - (0.8 * (total_weight / 225) * ArmorWeightMult), 0.05, 1)` where `ArmorWeightMult` is the config setting.

### Durability and Charge
Equipped armor provide protection in its respective region until it is fully destroyed, at which point it will disappear. The amount of protection provided is subject to a maximum cap (90% for most damage types), and varies depending on damage type. Even non-protective equipment will be damaged.

Some items, like NV Goggles and Gas Masks, have a limited charge of some resource, either Electricity or Chemicals currently. Running out of the resource will render the item useless. To recharge, stand near the resource and click the recharge button near the menu.


# Armor Types

## Eyes / Mouth & Nose
### Gas Mask
![](https://github.com/Jackarunda/gmod/blob/master/materials/entities/ent_jack_gmod_ezarmor_gasmask.png)
`5 Weight, 50 Durability, 100% Gas protection, 50% Radiation protection (Togglable)`

`100% Tear gas protection`

`Consumes chemicals`

Full face mask that provides protection from gas. Moderately blocks vision.

### Respirator
![](https://github.com/Jackarunda/gmod/blob/master/materials/entities/ent_jack_gmod_ezarmor_respirator.png)
`5 Weight, 50 Durability, 25% Gas protection, 50% Radiation protection (Togglable)`

`50% Tear gas protection`

`Consumes chemicals`

Mouth mask that partially protects from gas and radiation. Does not block vision.

### Ballistic Mask
![](https://github.com/Jackarunda/gmod/blob/master/materials/entities/ent_jack_gmod_ezarmor_balmask.png)
`5 Weight, 100 Durability, 100% Defense (Togglable)`

Bulletproof steel face mask that completely blocks bullets from hitting the face. Effective but breaks easily. Severely blocks vision.

### Night Vision Goggles
![](https://github.com/Jackarunda/gmod/blob/master/materials/entities/ent_jack_gmod_ezarmor_nvgs.png)
`5 Weight, 50 Durability (Togglable)`

`Provides night vision`

`Consumes electricity`

Lights up the area in your view. Can be difficult to use in bright places.

### Thermal Goggles
![](https://github.com/Jackarunda/gmod/blob/master/materials/entities/ent_jack_gmod_ezarmor_thermals.png)
`5 Weight, 50 Durability (Togglable)`

`Provides thermal vision`

`Consumes electricity`

"Hot" objects will be lit up in your view. This includes players, NPCs, and recently used vehicles (HL2, simfphys, LFS, Gredwich Emplacements).

## Ears
### Headset
![](https://github.com/Jackarunda/gmod/blob/master/materials/entities/ent_jack_gmod_ezarmor_headset.png)
`5 Weight, 50 Durability`

`Provides communications`

`Consumes electricity`

A headset that allows for secret communication. When engaged, only players designated as friends in `jmod_friends` can see your chat messages or hear your voice chat. If a nearby Aid Radio is enabled, you can also contact it remotely.

## Helmets (Head)

A set of helmets that protect the head region. Riot and Ultra Heavy helmets come with a togglable faceplate, which also protects the face when engaged.

### Light Helmet
![](https://github.com/Jackarunda/gmod/blob/master/materials/entities/ent_jack_gmod_ezarmor_lhead.png)
`10 Weight, 100 Durability, 80% Defense`

### Medium Helmet
![](https://github.com/Jackarunda/gmod/blob/master/materials/entities/ent_jack_gmod_ezarmor_mhead.png)
`15 Weight, 150 Durability, 90% Defense`

### Heavy Helmet
![](https://github.com/Jackarunda/gmod/blob/master/materials/entities/ent_jack_gmod_ezarmor_hhead.png)
`20 Weight, 200 Durability, 100% Defense`

### Riot Helmet
![](https://github.com/Jackarunda/gmod/blob/master/materials/entities/ent_jack_gmod_ezarmor_riot.png)
`15 Weight, 150 Durability, 80%/90% Head/Face Defense (Togglable)`

### Heavy Riot Helmet
![](https://github.com/Jackarunda/gmod/blob/master/materials/entities/ent_jack_gmod_ezarmor_rioth.png)
`25 Weight, 250 Durability, 90%/100% Head/Face Defense (Togglable)`

### Ultra Heavy Helmet
![](https://github.com/Jackarunda/gmod/blob/master/materials/entities/ent_jack_gmod_ezarmor_maska.png)
`35 Weight, 400 Durability, 100% Head/Face Defense (Togglable)`

## Torso

A set of bulletproof vests that protect the chest and stomach. Defense percentage is for chest (upper torso) and abdomen (lower torso) respectively. The stomach is protected 2/3 by abdomen armor and 1/3 by pelvis armor.

### Light Vest
![](https://github.com/Jackarunda/gmod/blob/master/materials/entities/ent_jack_gmod_ezarmor_ltorso.png)
`5 Weight, 350 Durability, 80%/50% Defense`

### Medium-Light Vest
![](https://github.com/Jackarunda/gmod/blob/master/materials/entities/ent_jack_gmod_ezarmor_mltorso.png)
`10 Weight, 450 Durability, 85%/60% Defense`

### Medium Vest
![](https://github.com/Jackarunda/gmod/blob/master/materials/entities/ent_jack_gmod_ezarmor_mtorso.png)
`20 Weight, 575 Durability, 90%/70% Defense`

### Medium-Heavy Vest
![](https://github.com/Jackarunda/gmod/blob/master/materials/entities/ent_jack_gmod_ezarmor_mhtorso.png)
`40 Weight, 550 Durability, 95%/80% Defense`

### Heavy Vest
![](https://github.com/Jackarunda/gmod/blob/master/materials/entities/ent_jack_gmod_ezarmor_htorso.png)
`80 Weight, 700 Durability, 100%/90% Defense`

## Pelvis

There is only one Standard piece of pelvis armor, which blocks 34% of all stomach damage.

### Standard Pelvis Armor
![](https://github.com/Jackarunda/gmod/blob/master/materials/entities/ent_jack_gmod_ezarmor_spelvis.png)
`10 Weight, 300 Durability, 20% Defense`

## Limbs

Several sets of armor for their respective limbs.

Shoulder and Thigh armor blocks 50% of limb damage, while Forearm and Calf armor blocks the remaining 50%.

### Light Shoulder Armor
![](https://github.com/Jackarunda/gmod/blob/master/materials/entities/ent_jack_gmod_ezarmor_llshoulder.png)
`5 Weight, 150 Durability, 80% Defense`

### Heavy Shoulder Armor
![](https://github.com/Jackarunda/gmod/blob/master/materials/entities/ent_jack_gmod_ezarmor_hlshoulder.png)
`15 Weight, 250 Durability, 100% Defense`

### Light Thigh Armor
![](https://github.com/Jackarunda/gmod/blob/master/materials/entities/ent_jack_gmod_ezarmor_llthigh.png)
`10 Weight, 150 Durability, 80% Defense`

### Heavy Thigh Armor
![](https://github.com/Jackarunda/gmod/blob/master/materials/entities/ent_jack_gmod_ezarmor_hlthigh.png)
`25 Weight, 200 Durability, 100% Defense`

### Standard Forearm Armor
![](https://github.com/Jackarunda/gmod/blob/master/materials/entities/ent_jack_gmod_ezarmor_slforearm.png)
`10 Weight, 150 Durability, 95% Defense`

### Standard Calf Armor
![](https://github.com/Jackarunda/gmod/blob/master/materials/entities/ent_jack_gmod_ezarmor_slcalf.png)
`15 Weight, 250 Durability, 40% Defense`