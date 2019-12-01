JMod has a robust JSON-based configuration system that allows you to change almost every aspect of it with a text file.

The config file is located at `Garry's Mod/garrysmod/data/jmod_config.txt`. Open it with your favorite text editor, but it is strongly recommended you do *not* use Windows's Notepad (a good alternative is Notepad++).

For those of you who know JSON, everything should be straightforward. However, if you are unfamiliar with it, take note that **indentation, commas and brackets are very important** and you should preserve the format given in the file. Use an online JSON parser ([like this one](http://json.parser.online.fr/)) to make sure you do not make errors.

After making your desired changes, use the concommand `jmod_reloadconfig` to refresh the configuration file (if you are in a game already).

Note that config files can get obsolete as new updates push new features. If it happens to you, your outdated config file will be renamed as `jmod_config_old.txt` in the same folder.