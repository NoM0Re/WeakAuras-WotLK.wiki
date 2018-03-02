Each entry in the states table will be shown as a separate display. For each individual state, the following properties can be set:
- `changed`: Always set this to true for states that were changed, otherwise those changes won't become visible
- `show`: Controls whether the display is visible. Note, that states that have show set to false are automatically removed.
- `name`: The name, returned by %n
- `icon`: The icon
- `stacks`: The stack count, returned by %s
- `index`: Sets the order the output will display in a dynamic group (if sorting isn't selected on the group)

Progress information can be set by either setting:
- `progressType` to `static` and
- `value` and `total`

Or by setting:
- `progressType` to `timed` and
- `expirationTime` *and* `duration`
- Note, if you change `expirationTime`, you need to also set `resort` to true.
- Also if `autoHide` is set to `true`, the display is automatically hidden after `expirationTime`.

**A full list of state table values**
```LUA
state.show = boolean
state.changed = boolean
state.name = string
state.stacks = number
state.index = string or number -- but don't mix types!
state.resort = boolean
state.progressType = "static" or "timed" -- string
state.value = number -- used if "static"
state.total = number -- used if "static"
state.duration = nunber -- used if "timed"
state.expirationTime = number -- used if "timed", value of GetTime()
state.autoHide = boolean -- used if "timed", hides when expirationTime passed
state.icon = number or string -- icon ID or path, used in icons and progress bars
state.texture = number or string -- icon ID or path, used in textures
state.customField = value -- custom fields can be added to state as required
```

An example:
```lua
function(allstates, event)
    for _, v in pairs(allstates) do
        v.show = false;
        v.changed = true;
    end

    for i = 1, GetCurrencyListSize() do
        local name, isHeader, isExpanded, isUnused, isWatched, count, icon, maximum, hasWeeklyLimit, currentWeeklyAmount, unknown = GetCurrencyListInfo(i)
        if (not isHeader and not isUnused) then
            allstates[i] = allstates[i] or {};
            local state = allstates[i];
            state.show = true;
            state.changed = true;
            state.name = name;
            state.progressType = "static";
            state.value = count;
            if (maximum == 0) then
                state.total = math.pow(10, floor(log(count) / log(10)) +1)
            else
                state.total = maximum;
            end
            state.icon = icon;
        end
    end
    return true
end
```

Each state is also passed into the Animations and Display functions for you in the `aura_env.state` variable.
Animations example:
```Lua
function()
    if not aura_env.state then return 0, 0, 0, 1 end  -- error checking.
    if aura_env.state.name == "Green" then
        return 0, 1, 0, 1 -- Reminder: return R, G, B, Alpha (using numbers between 0 and 1)
    elseif aura_env.state.name == "Red" then
        return 1, 0, 0, 1
    elseif aura_env.state.name == "Blue" then
        return 0, 0, 1, 1
    else
        return 1, 1, 1, 1
    end 
end
```
Each variable that you save in the state can be accessed like this and will run these scripts for each state.