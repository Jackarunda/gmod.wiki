One of the latest additions to JMod is the reworked armor system (not to be confused with JIDS armor). These armor pieces have many equip regions, have durability and weight, and provide a balanced set of protective gear.

# Usage and Behavior

All armor can be crafted or requested from the Aid Radio. Once it is acquired, hold Walk and Use (ALT+E) to bring up a coloring menu where you can set the armor color before wearing it.

To unequip armor, type in chat `*armor*` or use concommand `jmod_ez_armor`. This will drop all armor pieces on you.

Face equipment, including the ballistic mask and gas mask, can be toggled on and off. Type in chat `*mask*` or use concommand `jmod_ez_mask`. When taken off, they do not provide protection but also do not block your view.

Equipped armor provide protection in its respective region until it is fully destroyed, at which point it will disappear. The amount of protection provided is subject to a maximum cap (90% for most damage types).

Every armor piece has a weight value, which totals up and determines how slow the player walks. The equation for this is `speed_fraction = math.Clamp(1 - (0.8 * (total_weight / 225) * ArmorWeightMult), 0.05, 1)` where `ArmorWeightMult` is the config setting.

# Armor Types

## Face
### Gas Mask
`5 Weight, 50 Durability, 100% Gas protection, 50% Radiation protection`

Full face mask that provides protection from gas. Filter has limited durability and mask will break after extensive use. Moderately blocks vision.

### Ballistic Mask
`5 Weight, 100 Durability, 100% Defense`

Bulletproof steel face mask that completely stops bullets from hitting the face. Has maximum defense but very weak durability. Severely blocks vision.

## Helmets (Head)

A set of helmets that protect the head region (excluding the face).

### Light Helmet
`10 Weight, 100 Durability, 40% Defense`

### Medium Helmet
`15 Weight, 150 Durability, 70% Defense`

### Heavy Helmet
`20 Weight, 200 Durability, 100% Defense`

## Torso

A set of bulletproof vests and armor pieces that protect the chest region. They alone can only block 67% of torso damage, with the remaining covered by pelvis armor.

### Light Armor
`5 Weight, 300 Durability, 20% Defense`

### Medium-Light Armor
`10 Weight, 400 Durability, 35% Defense`

### Medium Armor
`20 Weight, 500 Durability, 50% Defense`

### Medium-Heavy Armor
`40 Weight, 550 Durability, 65% Defense`

### Heavy Armor
`80 Weight, 600 Durability, 80% Defense`

## Pelvis

There is only one Standard piece of pelvis armor, which blocks 33% of all torso damage.

### Standard Pelvis Armor
`10 Weight, 300 Durability, 20% Defense`

## Limbs

Several sets of armor for their respective limbs.

Shoulder and Thigh armor blocks 60% of limb damage, while Forearm and Calf armor blocks the remaining 40%.

### Light Shoulder Armor
`5 Weight, 150 Durability, 30% Defense`

### Heavy Shoulder Armor
`15 Weight, 250 Durability, 60% Defense`

### Standard Forearm Armor
`10 Weight, 150 Durability, 40% Defense`

### Standard Thigh Armor
`15 Weight, 250 Durability, 60% Defense`

### Standard Calf Armor
`15 Weight, 250 Durability, 40% Defense`