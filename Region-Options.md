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

# Region Types
All of the more interesting options are specific to each region type, or the type of WeakAura you have created. The following examples are broken into sections by type or subtype.

### Images/Texture functions
All image type regions share the same functions, it's just slightly different in how each is referenced.

Icon regions are at `WeakAuras.regions[aura_env.id].region.icon` this includes both Icon and Progress Bar types.

Texture regions are at `WeakAuras.regions[aura_env.id].region.texture` this includes both Texture and Progress Texture types.

```lua
-- Set the image
WeakAuras.regions[aura_env.id].region.icon:SetTexture("Interface\\Icons\\INV_Misc_QuestionMark")
WeakAuras.regions[aura_env.id].region.texture:SetTexture("Textures\\SpellActivationOverlays\\Eclipse_Sun")

-- Set the color (red, green, blue, alpha with values between 0 and 1)
WeakAuras.regions[aura_env.id].region.icon:SetVertexColor(0.6, 0.3, 0.3, 1);
WeakAuras.regions[aura_env.id].region.texture:SetVertexColor(0.6, 0.3, 0.3, 1);

-- Set desaturated/greyscale (use true or false)
WeakAuras.regions[aura_env.id].region.icon:SetDesaturated(true)
WeakAuras.regions[aura_env.id].region.texture:SetDesaturated(true)

-- Set alpha/transparency (value between 0 and 1)
WeakAuras.regions[aura_env.id].region.icon:SetAlpha(.5)
WeakAuras.regions[aura_env.id].region.texture:SetAlpha(.5)

-- Activate the "Button Glow" effect, usually accessed in the WeakAuras options through the Actions tab
-- Works with all region types but generally works most successfully with icons. Your mileage may vary.
ActionButton_ShowOverlayGlow(WeakAuras.regions[aura_env.id].region) -- on
ActionButton_HideOverlayGlow(WeakAuras.regions[aura_env.id].region) -- off
```

### Text functions
All text type regions share the same functions, it's just slightly different in how each is referenced.

Standard text regions are at `WeakAuras.regions[aura_env.id].region.text` this includes both text and Progress Bar (name/left side) types.

The right side of progress bars (the timer) is at `WeakAuras.regions[aura_env.id].region.timer`.

Icon text regions are at `WeakAuras.regions[aura_env.id].region.stacks` and `WeakAuras.regions[aura_env.id].region.text2`. Progress bar icons only have the stacks region.

```lua
-- Set the font size
WeakAuras.regions[aura_env.id].region.text:SetTextHeight(16)
WeakAuras.regions[aura_env.id].region.stacks:SetTextHeight(16)

-- Set the text color (red, green, blue, alpha with values between 0 and 1)
WeakAuras.regions[aura_env.id].region.text:SetTextColor(0, 1, 1, 1)
WeakAuras.regions[aura_env.id].region.stacks:SetTextColor(0, 1, 1, 1)
```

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

## Common Region functions

All used with `WeakAuras.regions[aura_env.id].region:FunctionName()`

* Color(r,g,b,a)
  * Main colour output of the aura. Icon colour for Icons, bar colour for Progress Bars, etc.
* SetAnchor(anchorPoint, relativeTo, relativePoint)
* SetOffset(x,y)
* SetDesaturated(bool)
* SetDurationInfo(duration, expirationTime, static, inverse)
    * Overrides the current cooldown/progress information of the aura. See [here](https://github.com/WeakAuras/WeakAuras2/wiki/Dynamic-Information#duration-info) for more.
* SetGlow(bool)
* SetIcon(iconIC|iconPath)
    * Used with Icons and the small Icon in Progress Bars. Overrides the `icon` Dynamic Info.
* SetInverse(bool)
    * Reverses the cooldown/progress direction.
* SetName(string)
    * Overrides the `name` dynamic info
* SetStacks(number)
* SetOrientation("HORIZONTAL"|"HORIZONTAL_INVERSE"|"VERTICAL"|"VERTICAL_INVERSE")
    * Progress Bar orientation.