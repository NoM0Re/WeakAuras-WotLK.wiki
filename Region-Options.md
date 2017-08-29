All elements within the WoW interface are called frames. These frames can contain regions; each region contains a piece of displayed content. It's important to note that content within a region can not have mixed formatting; any formatting you do is applied to the region as a whole, not pieces of the content.

Each WeakAura contains one or more regions. Most of the options available to these regions are included in the WeakAuras interface, but advanced users can tweak additional settings or change things dynamically through custom code.

All regions can be accessed at `WeakAuras.regions[aura_env.id].region` where `aura_env.id` is the WeakAura's unique name. It's a good idea to use `aura_env.id` so that changing the name of the WeakAura will not break the code. You can, however, use this to modify *other* WeakAuras by including the respective name.

Note: WeakAuras.regions[aura_env.id].region is a internal data structure of WeakAuras, it might change in future versions and you might get strange results for some calls.

## Some Basic Examples
```lua
-- Set the width
WeakAuras.regions[aura_env.id].region:SetWidth(100)

-- Set the height
WeakAuras.regions[aura_env.id].region:SetHeight(150)

-- Set the width and height
WeakAuras.regions[aura_env.id].region:SetSize(100, 150)
```

## Common/important Region functions

All used with `WeakAuras.regions[aura_env.id].region:FunctionName()`

* `Color(r,g,b,a)`
  * Main colour output of the aura. Icon colour for Icons, bar colour for Progress Bars, etc.
* `SetAnchor(anchorPoint, relativeTo, relativePoint)`
* `SetOffset(x,y)`
* `SetDesaturated(bool)`
* `SetDurationInfo(duration, expirationTime, static, inverse)`
    * Overrides the current cooldown/progress information of the aura. See [here](https://github.com/WeakAuras/WeakAuras2/wiki/Dynamic-Information#duration-info) for more.
* `SetGlow(bool)`
* `SetIcon(iconIC|iconPath)`
    * Used with Icons and the small Icon in Progress Bars. Overrides the `icon` Dynamic Info. `SetTexture()` for Texture auras.
* `SetInverse(bool)`
    * Reverses the cooldown/progress direction.
* `SetName(string)`
    * Overrides the `name` dynamic info
* `SetStacks(number)`
* `SetOrientation("HORIZONTAL"|"HORIZONTAL_INVERSE"|"VERTICAL"|"VERTICAL_INVERSE")`
    * Progress Bar orientation.

The functions listed above are all specific to WeakAuras and it's outputs. A full list of the methods inherited by a basic frame can be found [here](http://wowprogramming.com/docs/widgets/Frame).

## Examples of use:

```LUA
local region = WeakAuras.region[aura_env.id].region

region:Color(1,0,0,0.5) 
    -- Sets the aura to red and half opacity

region:SetAnchor("BOTTOMLEFT", WeakAuras.regions["Other Aura"].region, "TOPRIGHT")`
    -- Anchors the aura to another aura.

region:SetOffset(0, 10)
    -- Changes the aura's anchored offset. Up by 10 pixels

region:SetDesaturated(true)
    -- Makes the icon/texture greyscale

region:SetDurationInfo(5, GetTime()+5)
    -- Gives the aura new duration info to last 5 seconds from when this code is run
region:SetDurationInfo(UnitHealth("player"), UnitHealthMax("player"), true, true)
    -- Sets the aura's progress to be static, not timed, using the players health as the current value and their max health as the max value. This example is also inverts the progress bar so it grows the opposite way.

regions:SetGlow(true)
    -- Makes the aura glow

region:SetIcon(132089)
region:SetIcon([[interface/icons/ability_ambush.blp]])
    -- Sets the aura's icon to the Rogue's Stealth icon. https://www.wowhead.com/icons can help find icon IDs or icon Paths.
 
region:SetInverse(true)
   -- Inverts the progress direction

region:SetName(UnitName("player"))
   -- Sets the aura's `name` dynamic info to be the player's character name

region:SetStacks(UnitPower("player", 4))
    -- Sets the aura's `stacks` dynamic info to be the player's current Combo Points

region:SetOrientation("VERTICAL")
    -- Changes the progress bar's orientation to be vertical.
```

## Specific frames within the aura regions

These frames inherit all the expected methods of their types. For example, a FontString frame will have the methods listed [here](http://wowprogramming.com/docs/widgets/FontString).

### ICONS

* `cooldown` (Cooldown frame)
* `icon` (Texture)
* `stacks` (FontString)
    * This is the primary text.
* `text2` (FontString)
    * Secondary text frame.

### Progress Bars

* `border` (Frame)
* `bar` (sub-region)
    * `fg` (Texture - foreground)
    * `bg` (Texture - background)
    * `spark` (Texture - spark)
* `icon` (Texture)
* `stacks` (FontString - text _on icon_)
* `text` (FontString - Left Text)
* `timer` (FontString - Right Text)

### Texture

* `texture` (Texture)

### Text

* `text` (FontString)

### Progress Texture

* `Background` (Texture)
* `Foreground` (Texture)

### Model

* `Border` (Frame)
* `model` (PlayerModel)

### 3D Model function
3D model type regions have a few unique functions and the region can be modified at `WeakAuras.regions[aura_env.id].region.model`.

```lua
-- Set the display positioning of the model (z, x, y)
WeakAuras.regions[aura_env.id].region.model:SetPosition(-5, 0, 10);

-- Set the rotation of the model in radians
WeakAuras.regions[aura_env.id].region.model:SetFacing(rad(180));
WeakAuras.regions[aura_env.id].region.model:SetFacing(3.14); -- these do the same thing

-- Change the model (note that you may need to adjust the z, x, y positioning)
WeakAuras.regions[aura_env.id].region.model:SetModel("Creature\\Arthaslichking\\arthaslichking.m2")

-- Change the model to match a unitID
WeakAuras.regions[aura_env.id].region.model:SetUnit("target")

-- Change animation speed
local elapsed=0
WeakAuras.regions[aura_env.id].region.model:SetScript("OnUpdate", function(self, elaps)
        elapsed = elapsed + (elaps * 500); -- the important bit is right here: 1000 = normal speed, 500 = half speed, etc
        self:SetSequenceTime(0, elapsed);
end);
```

# Clones

The above info applies to non-cloning auras. That is those that don't use `auto-clone` options in their triggers (aura-group/multitrigger, some event triggers etc.) nor custom triggers that use the Trigger State Updater to create clones. The regions belonging to those clones can be accessed however, and is most simply done by using:
```LUA
WeakAuras.GetRegion(aura_env.id, aura_env.cloneId)
```
This acquires the equivalent region to `WeakAuras.regions[aura_env.id].region` in a non-cloning aura. 

`aura_env.id` and `aura_env.cloneId` are available in custom functions throughout an aura so they can be used to acquire the clone region in the majority of cases. If doing something a bit more left field then you may need to supply those IDs yourself.