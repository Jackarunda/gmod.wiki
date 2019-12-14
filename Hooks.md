# Server
## `JMod_CanRadioRequest(ply, transceiver, pkg)`
### Description

This hook is called when a player requests a package with the Aid Radio. Use it to add restrictions to packages under certain conditions.

### Arguments:
1. **Entity** `ply` - The player who requested aid.
2. **Entity** `transceiver` - The radio that was used.
3. **String** `pkg` - Name of the package. (Get package info with `JMOD_CONFIG.RadioSpecs.AvailablePackages[pkg]`)

### Returns:
1. **Boolean** `override` -  If `false`, the radio request is denied.
2. **String** `msg` - Message given the the player if the request is denied. (Make it tacticool!)

### Example:
```lua
hook.Add("JMod_CanRadioRequest", "MyRadioHook", function(ply, radio, pkg)
    if pkg == "antimaterial" and not ply:IsAdmin() then
        return false, "negative, only admins can call this."
    end
end)
```
This code snippet restricts antimaterial to admins only.