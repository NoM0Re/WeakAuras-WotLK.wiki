# Actions

## On Init

* No `function()` ... `end` required. 
* Nothing sent in. 
* No return expected. 

Init does not run each time the Aura is loaded, it runs once when the aura is first loaded then never again until a UI reload/restart or if WA config is opened and changes made to this code block or to Custom Options. 

This code block is exceptionally useful for creating settings (any settings that users may want to alter should be done with [Custom Options](https://github.com/WeakAuras/WeakAuras2/wiki/Custom-Options)), tables of data, or functions. Anything that will be used throughout your Aura, or repeatedly by a function. Create variables like this in the [`aura_env`](https://github.com/WeakAuras/WeakAuras2/wiki/aura_env) table.

If the Aura you're making produces clones then this code block runs before they exist and so `aura_env.state` won't exist and `aura_env.region` will refer to the "base" Aura, not any clones you create later. 

## On Show

* No `function()` ... `end` required. 
* Nothing sent in. 
* No return expected. 

On Show runs once when the Aura as a whole change from not being active to being active. Then will not run again until it hides, and shows again. 

If the Aura you're making produces clones then this code block will run for each clone that is shown. And `aura_env.state` and `aura_env.region` carry that clone's info. 

## On Hide

* No `function()` ... `end` required. 
* Nothing sent in. 
* No return expected. 

On Hide runs once when the Aura as a whole change from being active to not being active. Then will not run again until it shows, and hides again. 

If the Aura you're making produces clones then this code block will run for each clone that hides. And `aura_env.state` and `aura_env.region` carry that clone's info. 

## Chat Message - Custom Code

This code block is accessed by using the Chat Message option, with `%c` in the Message text. The string(s) you return will be inserted into the message that you send. 

Although it's likely that Custom Text functions in Actions will be much simpler than those in Display, all the info is the same so see [below for extensive details](https://github.com/WeakAuras/WeakAuras2/wiki/Custom-Code-Blocks#custom-text)

# Display

## Custom Text

##### If the trigger currently providing Dynamic Info uses "timed" duration info (e.g. buff duration) then:

```LUA
function(expirationTime, duration, progress, formatedDuration, name, icon, stacks)
```

* `expirationTime` - `number` When the displayed timer will expire, relative to `GetTime()`
* `duration` - `number` The total number of seconds, e.g. `123`
* `progress` - `string` A formatted string showing remaining duration, equivalent of the `%p` text replacement
* `formatedDuration` - `string` A formatted string showing minutes if applicable, e.g. `2:03`, equivalent of the `%t` text replacement
* `name` - `string` Whatever string the active trigger carries on its Name Info, equivalent of the `%n` text replacement
* `icon` - `string` A formatted string with the [Escape Sequences](https://wow.gamepedia.com/UI_escape_sequences) needed 
to display the Dynamic Info's icon in text, equivalent to the `%i` text replacement.
* `stacks` - `number` The value carried by the Dynamic Info's Stacks, equivalent to `%s`

Despite looking like a number when below a minute, the "progress" value is actually a formatted string and shouldn't be used for arithmetic. If you need a remaining duration in your custom function then calculate yourself. e.g. 

```LUA
function()
  if aura_env.state and aura_env.state.duration and aura_env.state.duration > 0 then
    local remaining = aura_env.state.expirationTime - GetTime()
    return remaining > 3600 and ceil(remaining/3600).."h" or remaining > 60 and ceil(remaining/60).."m" or floor(remaining)
  end
end
```

##### If the trigger currently providing Dynamic Info uses "static" duration info (e.g. health values) then:

```LUA
function(total, value, value, total, name, icon, stacks)
```    

* `total` - `number` The total or max value, equivalent to the `%t` text replacement 
* `value` - `number` The current value carried by dynamic Info, equivalent to the `%p` text replacement
* `value` and `total` are repeated just to match argument positions with those with timed info. 
* Other args are as above.  

##### Expected return:

```LUA
return string[, string, string]
```

* You can return multiple values.
* You can return `nil`, it will be handled as an empty string.

##### "Update Custom Text On..."

Above this code block in the interface is a setting "Update Custom Text On..."

* "Trigger Update" will fire the custom function when the Dynamic Info from any trigger in the Aura changes in any way. It will not fire when a custom trigger returns true from its trigger function unless that custom trigger also adjusts one of the Dynamic Infos it carries
* "Every Frame" will fire the custom function every time the screen redraws (your Frames Per Second). This should be avoided where possible, since it means it will often be running when there is no change to update. When it _is_ necessary though, don't worry too much, just code your function with efficiency in mind. Any application where you're outputting a timer will inevitably require "Every Frame". 

##### Useful further reading: 
* [Text Replacements](https://github.com/WeakAuras/WeakAuras2/wiki/Text-Replacements)

## Custom Anchor Function

* No args are sent in to the function
* It is Fired on [Trigger Update](https://github.com/WeakAuras/WeakAuras2/wiki/Custom-Code-Blocks#update-custom-text-on)
* Expected return is a reference to a [UI Frame](https://wow.gamepedia.com/UIOBJECT_Frame). This frame can be a WA Aura/region, a Blizzard UI element, or another Addon's frame. 

This example, using with a **Status - Cast** trigger with setting **Unit = Player**, will anchor the region to your target's nameplate
```lua
function()
    if aura_env.state.destUnit then
        return C_NamePlate.GetNamePlateForUnit(aura_env.state.destUnit)
    end
end
```

For dynamically anchoring multiple auras to multiple frames refer to dynamic group [Custom Grow Functions](https://github.com/WeakAuras/WeakAuras2/wiki/Custom-Dynamic-Group#custom-grow) and [Group by Frame](https://github.com/WeakAuras/WeakAuras2/wiki/Custom-Dynamic-Group#group-by-frame)

# Trigger

## Custom Activation

* One argument sent in to the function, the `triggers` table, an array containing a boolean for the activated state of each trigger in the Aura
* Runs when any trigger in the Aura's "active" state changes from false to true or vice versa.
* Expected return is a single Boolean for whether the Aura should show or not. 

Example - this example function would display the aura if trigger 1 is active and at least one of triggers 2 or 3 is also active.
```LUA
function(triggers)
  return triggers[1] and (triggers[2] or triggers[3])
end
```

See [this page](https://github.com/WeakAuras/WeakAuras2/wiki/Aura-Activation-and-Deactivation) for general info on Activation. 

## Custom Trigger

* Args sent in to the function depend on the trigger type, see below
* Expected return is a boolean for whether the trigger should be active or not. 

##### Args

* If you use Custom - Status - Every Frame, then no args will be sent in to the function.
* If you use Custom Status - Event(s) - <listed events> or Custom - Event(s) - <listed events>, then WA will send the event name as the first arg, followed by the event's own args, into your function. 
* If you use Custom - Trigger State Updater then WA will always send the `allstates` table as the first arg
  * If you use Every Frame then there will be no following args.
  * If you use Event(s) - <listed events>, then the second arg will be the event's name, followed by the event's own args.

##### Examples

Using Custom - Status - Event - [UNIT_HEALTH](https://wow.gamepedia.com/UNIT_HEALTH)
```LUA
function(event, unit)
    if unit == "player" then
        return UnitHealth("player") > 1000
    end
end
```

Using Custom - Event - [CLEU](https://wow.gamepedia.com/COMBAT_LOG_EVENT)
```LUA
function(event, timestamp, subEvent, hideCaster, sourceGUID, sourceName, sourceFlags, sourceRaidFlags, destGUID, destName, destFlags, destRaidFlags, ...)
    if subEvent == "SPELL_CAST_SUCCESS" and sourceGUID == UnitGUID("player") then
        return true
    end
end
```

Using Custom - TSU - Event - [UNIT_HEALTH](https://wow.gamepedia.com/UNIT_HEALTH)
```LUA
function(allstates, event, unit)
    if unit == "player" then
        allstates[""] = {
            show = true,
            changed = true,
            progressType = "static",
            value = UnitHealth("player"),
            total = UnitHealthMax("player"),
        }
        return true
    end
end
```

##### Further reading:

* [Custom Triggers Wiki page](https://github.com/WeakAuras/WeakAuras2/wiki/Custom-Triggers)
* [TSU Wiki page](https://github.com/WeakAuras/WeakAuras2/wiki/Trigger-State-Updater-(TSU))
  * With TSU being an advanced trigger type it is strongly advised to read the full wiki page for it before using. 

## Custom Untrigger

* Args sent in to this function are the same as those in the Trigger 
* Expected return is a boolean. Return true if the trigger *should* untrigger, false if it should remain active. 
* The Untrigger function only runs if the trigger returns false/nil. 

## Duration Info

* One arg sent in, the "trigger" table. This arg is sent for internal WA reasons and is unlikely to ever be useful to users. 
* Expected return - Duration Info can either carry a timer or a static value/total, the values returned are slightly different in each case 

###### Returned values

* Timed info should simply return two values `return duration, expirationTime`
  * `duration` - `number`, total duration of the timer in seconds
  * `expirationTime` - `number`, relative to GetTime(), when the timer will expire. 
* Static info should return three, `return value, total, isStatic`
  * `value` - `number`, the current value
  * `total` - `number`, the total or maximum value
  * `isStatic - `boolean`, this simply tells WA that the previous 2 values given should be interpreted as Static Duration rather than Timed. 

##### Further Reading:
* [Dynamic Info](https://github.com/WeakAuras/WeakAuras2/wiki/Dynamic-Information#duration-info)

## Name Info

* One arg sent in, the "trigger" table. This arg is sent for internal WA reasons and is unlikely to ever be useful to users. 
* Expected return is a single string. 

##### Further Reading:
* [Dynamic Info](https://github.com/WeakAuras/WeakAuras2/wiki/Dynamic-Information#name-info)

## Icon Info

* One arg sent in, the "trigger" table. This arg is sent for internal WA reasons and is unlikely to ever be useful to users. 
* Expected return is a valid texture path. This can be in the form of an iconID, or a path string. 
* This function is used for Icon and Progress Bar Aura Types, while Icon Info is used for Texture and Progress Texture Aura Types.  

##### Examples:

```LUA
function()
    return GetSpellTexture(123456)
end
```
```LUA
function() 
     return "Interface\\TargetingFrame\\UI-RaidTargetingIcon_1"
end
```

IconIDs can also be found through a database site like Wowhead ([example image](https://i.imgur.com/Wm3E2Ds.png)) or WoW.tools ([example link](https://wow.tools/files/#search=powerwordbarrier&page=1&sort=0&desc=asc))

##### Further Reading:
* [Dynamic Info](https://github.com/WeakAuras/WeakAuras2/wiki/Dynamic-Information#icon-info)

## Texture Info

**See [Icon Info](https://github.com/WeakAuras/WeakAuras2/wiki/Custom-Code-Blocks#icon-info).**

* This function is used for Texture and Progress Texture Aura Types, while Icon Info is used for Icon and Progress Bar Aura Types.  

## Stack Info

* One arg sent in, the "trigger" table. This arg is sent for internal WA reasons and is unlikely to ever be useful to users. 
* Expected return is a single number. 

The way the Conditions tab processes this Info is as a number so it will cause errors if you try to return a string or other value. 

##### Further Reading:
* [Dynamic Info](https://github.com/WeakAuras/WeakAuras2/wiki/Dynamic-Information#stack-info)

## Overlay Info

* One arg sent in, the "trigger" table. This arg is sent for internal WA reasons and is unlikely to ever be useful to users. 
* Expected return - Overlays can behave in two distinct ways and the returned values required in each case differ

##### Returned values

* For non-moving overlays `return left_value, right_value`
  * The values are numbers and relative to the `duration` of "timed" Duration Info, or the `total` of an "static" Duration Info.
  * you define both points of the Overlay
* For moving overlays `return direction, width`
  * `direction` - `string`, Either `"forward"` or `"backward"`, setting whether the Overlay should lead or trail the progressing edge of the Aura. 
  * `width` - `number`, relative to the `duration` or `total` defined in the Duration Info, setting the size of the Overlay. 

The Colours and Clipping Behaviours of each Overlay can be set in the Display tab. 

##### Further Reading:
* [Dynamic Info](https://github.com/WeakAuras/WeakAuras2/wiki/Dynamic-Information#custom-overlays)