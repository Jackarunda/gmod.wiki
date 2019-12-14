# Variable Configuration

JMod has a robust JSON-based configuration system that allows you to change almost every aspect of it with a text file.

The config file is located at `Garry's Mod/garrysmod/data/jmod_config.txt`. Open it with your favorite text editor, but it is strongly recommended you do *not* use Windows's Notepad (a good alternative is Notepad++).

For those of you who know JSON, everything should be straightforward. However, if you are unfamiliar with it, take note that **indentation, commas and brackets are very important** and you should preserve the format given in the file. Use an online JSON parser ([like this one](http://json.parser.online.fr/)) to make sure you do not make errors.

After making your desired changes, use the concommand `jmod_reloadconfig` to refresh the configuration file (if you are in a game already).

Note that config files can get obsolete as new updates push new features. If it happens to you, your outdated config file will be renamed as `jmod_config_old.txt` in the same folder.

# Lua Configuration

Some blueprints, like the HL2 Jeep, needs a special function to be spawned. You can add these functions without editing JMod as well.

You need to have an autorun Lua file. Either place one in `garrysmod/lua/autorun`, or `garrysmod/addons/YOUR_ADDON_NAME/lua_autorun`. The contents should look as follows:
```lua
-- Autorun file
AddCSLuaFile()

JMOD_LUA_CONFIG = {
    BuildFuncs = {
        spawnMyThing = function(playa, position, angles)
            local Ent = ents.Create("my_special_thing")
            Ent:SetModel("models/mymodel.mdl")
            Ent:SetPos(position)
            Ent:SetAngles(angles)
            Ent.Owner=playa
            Ent:Spawn()
        end
    }
}
```

After that, you can use the name of the function as part of the config file, as follows:
```json
"Blueprints": {
	"My Blueprint": [
		"FUNC spawnMyThing",
		{
			"parts": 500.0,
			"advparts": 100,
		},
		2.0
	]
}
```