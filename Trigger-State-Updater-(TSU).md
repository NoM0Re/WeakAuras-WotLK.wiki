### Introduction ###

At its core the Trigger State Updater trigger type (referred to as "TSU") provides a way to create "states", in common parlance these are sometimes called "clones". That is many separate regions with their own separate Dynamic Info from a single trigger. If you're familiar with `event` type triggers or "full scan" aura triggers that provide the "auto-clone" option then you'll understand the concept. The clones will all take their general settings from the Aura's main settings so positioning them will usually require a Dynamic Group or some intricate coding. Likewise all other settings. All clones will share the colour set in the Display tab, the text settings, sizing and so on, unless you specifically code around it. 

### The "allstates" table ###

So how do you make a new State/Clone? When you make a new trigger with the Trigger State Updater type, WeakAuras will send the `allstates` table into that function as the first arg. You make a new State by adding a subTable to `allstates` containing some specific settings, then returning `true` from the function. 

## States and Settings ##

When creating your `state` subTable in `allstates` the following settings can be used:
* `changed = boolean`: Always set this to true for states that were changed, otherwise those changes won't become visible
* `show = boolean`: Controls whether the display is visible. Note, that states that have show set to false are automatically removed.
* `name = string`: The name, returned by %n
* `icon = number or string`: IconID or TexturePath, used in icons and progress bars
* `texture = number or string`: IconID or TexturePath, used in textures
* `stacks = number`: The stack count, returned by %s
* `index = number or string`: Sets the order the output will display in a dynamic group (if sorting is set to "none" on the group). Strings **or** numbers are fine but DO NOT MIX TYPES!

Progress information can be set by either setting:
* `progressType = "timed"`
* * `expirationTime = number`: relative to `GetTime()`
* * `duration = number`: total duration of the bar in seconds
* `progressType = "static"`
* * `value = number` 
* * `total = number`
* `resort = boolean`: Set to true if you want changes to a state's expirationTime to affect the sorting. 
* `autoHide = boolean`: Set to `true` to make the display automatically hide after `expirationTime`.

The only other thing to mention in the `state` settings is that you can add your own fields to the state. These won't be processed by WeakAuras or have any effect in themselves but it attaches some info to that state that you can use in various ways. 
* `customField = value`

### Example Trigger Function ###

This simple example aims to make a cast bar for any group members that cast a specific spell.
It would use `custom - event - COMBAT_LOG_EVENT_UNFILTERED` for the trigger settings and the following in the trigger: 
```lua
function(allstates, event, _, subEvent, _, _, sourceName, _, _, _, _, _, _, spellID)
    if subEvent == "SPELL_CAST_START" 
    and UnitExists(sourceName) 
    and spellID == 123456
    -- So first just basic stuff. Is the combat log event one we care about? 
    -- UnitExists(sourceName) is a quick way to see if the caster is in our group since unit names are also unitIDs for group members.
    then
        local name, _, _, icon, startMS, endMS = UnitCastingInfo(sourceName)
        -- We gather the info we need
        if name then -- quick nil check
            -- calculate the duration info we'll need
            local duration = (endMS - startMS) / 1000
            local expiration = endMS / 1000
            -- and this is the TSU bit! 
            -- We're making a new subTable in `allstates` using the sourceName as the table key.
            allstates[sourceName] = {
                show = true,
                changed = true,
                progressType = "timed",
                duration = duration,
                expirationTime = expiration,
                name = name,
                icon = icon,
                caster = sourceName,
                autoHide = true,
            }
        end
    end
    return true
    -- and once we return true, WA will process the additions to `allstates` and create the new clone. 
end
```
### State Table Keys ###

Controlling the table key you use when you create a state gives control over how States are altered, overwritten, or when more clones are made. Of course overwriting an existing state table with new info will change that existing state. If you always used `allstates["state"]` as your only key then you would never make more clones but will always overwrite the first. If you used `allstates[#allstates+1]` then you'd *always* make new clones. However if you know which bars you will want to show and when, then overwriting is actually useful.     
Say, using the above example function, you wanted to track casts of 3 given spellIDs, but only ever wanted to show the most recent use of each of the spells no matter who cast it. You could use the spellID as the State key and the overwriting will handle itself. 

### "aura_env.state" ###

All the info that is put into a state in the trigger function is also passed into the various custom code functions around the Aura (e.g. Animations, Custom Text, On Show/Hide, etc.). You can access this info using the `aura_env.state` variable.

*Animations example:*
If we had also added a field to our state called `colour` and we set that to be either "Red", "Green", or "Blue" then we could access that info in an animation function and use it to alter the colour of *that specific clone*. 
```Lua
function()
    if not aura_env.state then return 0, 0, 0, 1 end  -- error checking.
    if aura_env.state.colour == "Green" then
        return 0, 1, 0, 1 -- Reminder: return R, G, B, Alpha (using numbers between 0 and 1)
    elseif aura_env.state.colour == "Red" then
        return 1, 0, 0, 1
    elseif aura_env.state.colour == "Blue" then
        return 0, 0, 1, 1
    else
        return 1, 1, 1, 1
    end 
end
```
Each variable that you save in the state can be accessed like this and will run these scripts for each state.
Imagine that instead of a simple string "Red" you instead sent a small table of RGB values. `colour = {1,0.25,0}`. Then your animation function can simply output the RGB values from that table. The possibilities that are opened up with custom fields are massive. 

### State Fields and Text Output ###

Also worth noting that all field in the State can be outputted in text directly using `%fieldName`. In the full Trigger function example above the custom field "caster" is added to the State. Without needing any custom text function the value of that field, the caster's name, can be outputted, using `%caster` 

### Other bits and bobs ###
If you're running a TSU function every frame then you're very often wanting to check the status of something and make Displays for stuff that is currently active. But you may not necessarily want to track actual changes, such as seeing what *was* active and now is no longer. To allow the easy removal of inactive clones in cases like that the snippet below is used to clear out the allstates table entirely, before creating new states. 
```LUA
for _, v in pairs(allstates) do
    v.show = false;
    v.changed = true;
end
```