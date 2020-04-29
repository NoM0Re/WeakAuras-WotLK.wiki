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

**COPY DETAILS FROM DISPLAY!!**

This code block is accessed by using the Chat Message option, with `%c` in the Message text. The string you return will be inserted into the message that you send. 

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

* Useful further reading: [Text Replacements](https://github.com/WeakAuras/WeakAuras2/wiki/Text-Replacements)