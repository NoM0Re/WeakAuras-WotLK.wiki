**This page is for built-in features in Weak Auras that was either added specifically to help custom coders or are part of Weak Auras code base normally for the add-on itself.**  There are two types of environment we will list: variables and functions

**Note:** Since these are built-in variables and functions to the add-on itself they are subject to change at the developers discretion.

----

## Variables

### `aura_env`
`aura_env` is a built-in local table at the top of each aura declaration. This table allows you to set variables that are local to the entire aura it is in. This essentially allows you to make 'global' variables that other each function in your aura can access while also hiding the information from other auras.

To use `aura_env` for your own variables, simply assign it as a prefix to your variable name. **NOTE:** Do not localize this variable as it is already local to the aura. Doing so will result in a scope loss for the rest of that function. An example of its use would be:
```Lua
--Custom Trigger Function
function()
    -- Select the icon for either Moonkin form or Bear form.
    aura_env.icon = select(3, UnitBuff("player", "Moonkin Form")) or select(3, UnitBuff("player", "Bear Form"))
    return aura_env.icon -- If an icon is present, this will return true.
end

-- Custom Icon Function
function()
    -- Return the Icon we found. (Moonkin, Bear, or None)
    return aura_env.icon
end

```


`aura_env` currently has 3 values `id`, `cloneId` and `state`. 
* `id` simply outputs the name of the current aura.
* `cloneID` is used with "Trigger State Updater" where it will return unique ID for each state
* `state` is a table that stores information about the current state. This is only used in 'Trigger State Updater'. Use the below for loop to find more information about the state.
* `for k,v in pairs(aura_env.state) do print(k,v) end`

If you are still confused on how `aura_env` is initialized here is a quick example of what it may look like
```Lua
-- Combined Display function
function()
  -- Localized variables that are available across all Display functions
  local aura_env = {
  id = AURA_NAME
} -- example

  local trigger_function = function()
    -- Trigger code
  end

  local untrigger_function = function()
    -- Untrigger code
  end
end
```

### `WeakAuras.CurrentEncounter`
`WeakAuras.CurrentEncounter` is a table that holds some encounter information for a fight. You can access the information via the following internal variables:
* `id = encounter_id`
* `zone_id = ZoneMapID`
* `boss_guids = {}`

----

## Functions

### `WeakAuras.ScanEvents()`
`WeakAuras.ScanEvents` is a built-in function that is used by Weak Auras to pass in actual game events to the Add-on. Players can use this function to create custom events for their own needs which can be used to send events to either trigger or pass information to the aura itself or another aura.

The format for `WeakAuras.ScanEvents` is as follows: 
```Lua
WeakAuras.ScanEvents("CUSTOM_EVENT_NAME", argument1, argument2, ...)
```

Once this function is executed it will trigger an event you can capture using the event name you specified the same way you would use any normal WoW event. See [Event](https://github.com/WeakAuras/WeakAuras2/wiki/Custom-Triggers#event) for more information on how to use them.

##### Example
https://wago.io/4ypVLlCqb uses `ScanEvents` to pass information between two auras. Also uses `aura_env`.

### `WeakAuras.IsOptionsOpen()`
`WeakAuras.IsOptionsOpen()` is a useful function to check if the options menu in WeakAuras (accessed by `/wa`) is open.  You can use this function as a 'default' for any text or auras you have that may not have any data loaded while the options are open.  This functions returns a basic boolean value.
```Lua
if WeakAuras.IsOptionsOpen() then
    --Do default code when open
else
    --Do normal code when the options is not open.
end
```