"Region" is a general term in the WoW UI for a type of frame that can hold content. On this page, however, "Region" will refer specifically to the base frame of any Aura. For the most part WeakAuras provides settings in its config for changes you might want to make to Aura regions or their child frames, but advanced users can tweak additional settings or change things dynamically through custom code. It should be noted that doing so is moving out of "supported" uses of WeakAuras, so there can be no guarantee that changes made in future development won't affect work you do. 

All regions can be accessed from within the Aura with `aura_env.region` (which will return the specific clone region if called from code within a clone) or from outside with `WeakAuras.GetRegion(id, cloneId)`. 

_Note: You may see some auras which access `WeakAuras.regions`. This is a internal data structure of WeakAuras and is subject to change without prior warnings. Use `GetRegion` as a mildly safer alternative._

## Some Basic Examples
```lua
-- Set the width
aura_env.region:SetRegionWidth(100)

-- Set the height
aura_env.region:SetRegionHeight(150)
```

## Common/useful Region functions

All used with `aura_env.region:FunctionName()`

* `Color(r,g,b,a)`
  * Main colour output of the aura. Icon colour for Icons, bar colour for Progress Bars, etc.
* `SetAnchor(anchorPoint, relativeTo, relativePoint)`
* `SetOffset(x,y)`
* `SetOffsetAnim(x,y)`
* `SetDesaturated(bool)`
* `SetDurationInfo(duration, expirationTime, static, inverse)`
    * Overrides the current cooldown/progress information of the aura. See [here](https://github.com/WeakAuras/WeakAuras2/wiki/Dynamic-Information#duration-info) for more.
* `SetGlow(bool)`
* `SetIcon(iconID|iconPath)`
    * Used with Icons and the small Icon in Progress Bars. Overrides the `icon` Dynamic Info. `SetTexture()` for Texture auras.
* `SetInverse(bool)`
    * Reverses the cooldown/progress direction.
* `SetName(string)`
    * Overrides the `name` dynamic info
* `SetStacks(number)`
* `SetOrientation("HORIZONTAL"|"HORIZONTAL_INVERSE"|"VERTICAL"|"VERTICAL_INVERSE")`
    * Progress Bar orientation.

The functions listed above are all specific to WeakAuras and it's outputs. A full list of the methods inherited by a basic frame can be found [here](http://wowprogramming.com/docs/widgets/FontString.html).

## Examples of use:

```LUA
local region = aura_env.region

region:Color(1,0,0,0.5) 
    -- Sets the aura to red and half opacity

region:SetAnchor("BOTTOMLEFT", WeakAuras.GetRegion("Other Aura"), "TOPRIGHT")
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
    -- Sets the aura's icon to the Rogue's Stealth icon. https://www.wowhead.com/icons can help find icon IDs.
 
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

These frames inherit all the expected methods of their types. For example, a FontString frame will have the methods listed [here](https://wow.gamepedia.com/Widget_API#FontString).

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

* `background` (Texture)
* `foreground` (Texture)

### Model

* `Border` (Frame)
* `model` (PlayerModel)

### 3D Model function
3D model type regions have a few unique functions and the region can be modified at `aura_env.region.model`.

```lua
-- Set the display positioning of the model (z, x, y)
aura_env.region.model:SetPosition(-5, 0, 10);

-- Set the rotation of the model in radians
aura_env.region.model:SetFacing(rad(180));
aura_env.region.model:SetFacing(3.14); -- these do the same thing

-- Change the model (note that you may need to adjust the z, x, y positioning)
aura_env.region.model:SetModel("Creature\\Arthaslichking\\arthaslichking.m2")

-- Change the model to match a unitID
aura_env.region.model:SetUnit("target")

-- Change animation speed
local elapsed=0
aura_env.region.model:SetScript("OnUpdate", function(self, elaps)
        elapsed = elapsed + (elaps * 500); -- the important bit is right here: 1000 = normal speed, 500 = half speed, etc
        self:SetSequenceTime(0, elapsed);
end);
```

# Sub elements

Elements that can be added or removed in the Display tab are a new type of frame called a sub element. Currently there are 3 types of sub elements:

* `subtext` (FontString)
* `border` (Frame)
* `barmodel` (PlayerModel)

These may be accessed through `aura_env.region.subregions`, a table containing all of the elements listed in the Display tab of an aura.

# Clones

`aura_env.region` will give the "current" region in cloning Auras too, when used within the clone's functions (custom text, animations, Actions, etc.) "Cloning Auras" being those that use `auto-clone` options in their triggers (aura-group/multitrigger, some event triggers etc.) or custom triggers that use the Trigger State Updater to create multiple outputs. If you ever need to acquire clone regions and `aura_env.region` isn't an option then you can use: 
```LUA
WeakAuras.GetRegion("Aura name/ID", "Aura clone ID")
Within the aura these details are:
WeakAuras.GetRegion(aura_env.id, aura_env.cloneId)
```