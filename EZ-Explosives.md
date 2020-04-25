JMod has a suite of unique explosives each with their own quirks.

# Usage
All explosives can be picked up with the Use (E) key, and armed by holding down Walk and pressing Use (ALT+E). The detonation method varies depending on the type of explosive.

Some explosives are **sticky**, like the detpacks and time bombs. To stick to a surface, *Hold* the Use (E) key, and release it when looking at a surface.

Some explosives are **remotely detonated**, like detpacks and remote mini-nades. To detonate them, type `*trigger*` in chat (with asterisks) or use the concommand `jmod_ez_trigger`.

Some explosives are **proximity-based** can distinguish between friend and foe. To specify which players or teams are considered your ally, use the concommand `jmod_friends`.

Most explosives can be **defused** when armed. To do so, simply press Use (E) on them. The Time Bomb has to be defused when holding the Walk key (ALT+E).

# Small Explosives
![](https://imgur.com/vckkPEO.jpg)
### Detpacks
Sticky plastic explosives that are remotely triggered, and can unweld or break props and doors. 

Multiple detpacks near each other will combine their explosion into one much more powerful blast.

### Land Mines
Proximity explosives that explode when stepped on. They can be colored for camouflage purposes when arming.

Land mines have friendly detection and will not trigger near allies; however rough handling of it may cause accidental detonation.

### SLAMs
Tripwire activated shaped charge explosive. On detonation, sends a stream of lethal shrapnel in the direction of the laser, killing personnel and causing significant damage to vehicles. This can unweld prop vehicles and damage their passengers (even in seats).

SLAMs have friendly detection, and will not detonate when tripped by the owner, their allies, as well as props/vehicles owned by them.

SLAMs, like Mini-nades, can be used to trigger large explosives. This can be done by placing the SLAM on the large explosive and arming the SLAM.

### Mini Bounding Mines
Proximity explosive that jumps in the air and sprays fragment when triggered. Can only be armed by burying into soft surfaces (grass, dirt, sand, mud).

Bounding mines have friendly detection, and can be disarmed by pressing Use (E).

### Mini Claymore
Directional proximity explosive that sprays fragment in a cone in front of it. Has friendly detection.

### Satchel Charges
Explosive detonated by a connected blasting machine. When armed, the blasting machine will be detached and connected to the charge by cable. Triggering the blasting machine again (ALT+E) will detonate the connected explosive.

### Vehicle Mines
Heavy duty proximity explosive, also known as an AT mine. This mine will only trigger if a non-friendly vehicle comes within range, and is powerful enough to disable most tanks.

Vehicle Mines have friendly detection and will not trigger on its owner, allies, and any vehicles they are in.

# Pyrotechnic Explosives
![](https://imgur.com/zriQ3lc.jpg)
Pyrotechnic explosives are a special class of explosives that are triggered by an ignited fuse. Black powder lines formed by powder kegs can be used to trigger these explosives. Currently, this only includes Powder kegs, TNTs and Dynamites, and the latter two can also be ignited directly.

### Powder keg
A barrel of gunpowder. The powder keg cannot be triggered directly, but requires a black powder line leading to it.

Hold the Walk key and press Use (ALT+E) to unseal the keg. The keg will drop black powder to the ground, which can then be used to form a line. Hold Walk and press Use (ALT+E) to ignite the powder, or simply Use (E) to sweep away powder on the ground.

### TNT
An explosive detonated by a 10-second pyrotechnic fuse. 

### Dynamite
A small explosive stick detonated by a 7-second pyrotechnic fuse. It has similar properties to a grenade, and can be thrown far.

# Grenades
![](https://imgur.com/tde8UbV.jpg)
Grenades are a special type of small explosives. They can be thrown very far when held even without a Gravity Gun, and also has a soft throw when thrown with Secondary Attack (RMB).

Hold the Walk key and press Use (ALT+E) to prime the grenade, which also picks it up. Left click to perform a hard throw and right click to perform a soft throw. Press Use (E) again to drop it. 

When the grenade is dropped or thrown, its spoon drops and it is fully armed. If one wishes to cook the grenade, quickly double-tapping Use (E) can drop the spoon without throwing it.

### Flashbang
Vision-impairing grenade with a 2 second timed fuse. On detonation, produces a bright light flash that blinds players who see it. Blind duration is dependent on distance, and can be negated by looking away.

### Gas Grenade
Canister grenade with a 5 second timed fuse. On detonation, sprays poisonous gas in every direction. The volume of gas created is one-fourth that of the Fumigator.

### Frag Grenade
Fragmentation grenade based off the American M67, with a 5 second timed fuse. On detonation, it throws hundreds of lethal shrapnel with a large effective radius.

### Impact Grenade
High explosive grenade based off the British No. 69 (nice). It will explode on contact after removal of the safety cap.

### Incendiary Grenade
Canister grenade with 5 second timed fuse. On detonation, spreads napalm in a short area around itself, creating flames.

### Stick Grenade
Explosive/fragmentation grenade based off the German Stielhandgranate, with 5 second timed fuse. The stick design allows it to be thrown much further than regular grenades. 

A fragmentation sleeve can be toggled with SHIFT+ALT+E, which will create shrapnel instead of causing explosive damage.

### Gebalte Ladung (Bundle Stick Grenade)
A high explosive grenade with 5 second timed fuse. The extra payload on this grenade makes it much more powerful, but also harder to throw. Its name in German means "concentrated charge". 

### Sticky Bomb
Sticky high explosive grenade based off the British No. 74, with a 5 second timed fuse. After arming, it will stick to the first surface or object it makes contact with, including players and NPCs. It cannot be thrown as far as most grenades.

# Mini-Nades
![](https://imgur.com/es67AgX.jpg)
Mini-Nades are a set of relatively weak grenades. They can be used on their own, but are primarily used to trigger large explosives.
* Impact mini-nades are black and explode when hitting a surface. When used as fusing, they instead detect velocity change in the large explosive. It is the second strongest mini-nade.
* Proximity mini-nades are red and explode when enemies are within 80 HU. When used as fusing, the detection range is increased to 120 HU. It is the weakest mini-nade.
* Remote mini-nades are blue and detonates by remote trigger. It is the second weakest mini-nade.
* Timed mini-nades are yellow and explode 3 seconds after arming. When used as fusing, it instead detonates after 10 seconds. It is the strongest mini-nade.

To use a mini-nade as fusing, simply bump it into a large explosive when held. It will then be stuck to the explosive and can be armed. Mini-nades can be disarmed by doing any damage to it.


# Large Explosives
![](https://imgur.com/qeqcPCN.jpg)
Large explosives are more powerful and have noticeably different behavior among each other.

### Fougasse Mine
Directional explosive with tripwire fuse. When detonated, it fires napalm from the top surface, which then sticks to the ground and burns for up to 30 seconds.

### Fumigator
Poisonous gas canister with 5 second timed fuse. When detonated, it leaks its contents slowly into the surrounding area. Gas will fill rooms and damage living beings that breathe it in.

### Time Bomb
Powerful sticky plastic explosive with variable timed fuse. Defusal of the timed bomb is not instantaneous and requires multiple interactions, scaling with the initial time set. 

### Bombs (Small, Large, Mega)
High explosive impact bombs of varying sizes, intended to be dropped from aircraft.

Bombs have low drag and tends to travel in an arc. They can be welded to aircraft and dropped by typing `*bomb*` in chat or using concommand `jmod_ez_bombdrop`. This will remove all constraints the bomb has and releases it.

### Cluster Bomb
Canister bomb that carries small bomblets. When falling and close to the ground, it will automatically spray bomblets in a cone radius in front of it.

### Incendiary Bomb
Canister bomb that carries napalm. When falling and close to the ground, it will automatically spray napalm in a cone radius in front of it.

### Thermobaric Bomb
Canister bomb that carries a fuel-oxidizer mix, also known as fuel-air bombs or aerosol bombs. On detonation, it creates a large shockwave effective against fortifications.

### Rockets (HE, HEAT)
Self-accelerating projectiles with varied payloads. HE missiles have a large blast radius, while HEAT missiles have a small, directional blast that penetrates walls and armor.

To launch a rocket, first arm it by holding Walk and pressing Use (ALT+E), then type in chat `*launch*` or use concommand `jmod_ez_launch`. Each launch command will fire one missile, in order of arming. This will also remove all constraints, allowing you to weld missiles to vehicles.

# Micro Black Hole Generator
![](https://imgur.com/h6kE4LT.jpg)

While not technically an explosive, the Black Hole Generator boasts an unconventional and highly destructive payload, capable of sucking in objects in a large radius.

## Obtaining the Black Hole Generator

The generator is incredibly difficult to obtain when not in Sandbox mode. It can be crafted with the Build Kit, requiring of all things, 10 antimatter (one container). 

Unlike most other objects, antimatter cannot be directly ordered by the Aid Radio. Upon request, it will take the outpost around 10 minutes to retrieve stock, and only then will it be available for airdrop. The container is also highly volatile and can explode if thrown, making field assembly risky.

But perhaps the payoff is worth it...

## Usage and Behavior
![](https://imgur.com/u22PdVA.jpg)

To use the Black hole Generator, simply double tap Use (E). After it is armed, it will slowly begin to, by its namesake, generate a micro black hole. 

This process will take up to 90 seconds, during which the generator is both unstable and vulnerable. Damaging it during this process will likely disable the device permanently.

After the generator fully readies itself, it creates a micro black hole at the site of the generator, which slowly grows in size. Nearby objects and beings will experience an increasingly stronger pull force towards it, and is removed from existence if sucked in. At the tail end of its lifespan, the black hole will also emit lethal radiation, doing high damage to living beings within radius, before finally disappearing in a flash.

# Nuclear Bombs
![](https://imgur.com/4VUt082.jpg)
How about some atomic power! Don't let the small sizes of these explosives fool you - they have incredibly large effective radii, and can deliver lethal radioactive clouds even further. Truly a doomsday weapon for the most malicious of players.

## Obtaining Nukes
![](https://imgur.com/S3qLyiR.jpg)
Outside of sandbox, Nukes can be crafted with the Build Kit. Like the Black Hole Generator, nuclear bombs require a restricted crafting material, Fissile Material. One box contains 10 material; A **Nano Nuclear Bomb** requires 5, a **Micro Nuclear Bomb** requires 10, and a **Thermonuclear Bomb** requires 20.

## Usage and Behavior
![](https://imgur.com/2aZiMsv.jpg)
Nuclear Bombs can be detonated by impact or by remote trigger. On detonation, they will produce a glorious mushroom cloud, utterly destroy everything within its blast radius, and spread invisible radioactive dust that will make players sick.

The Nano Nuclear Bomb has an initial blast radius of 600 HU, and a shockwave up to 5000 HU.

The Micro Nuclear Bomb has an initial blast radius of 1500 HU, and a shockwave up to 16000 HU.

The Theromonuclear Bomb... Let's just say you won't survive that. Also, we recommend turning your headphones down.