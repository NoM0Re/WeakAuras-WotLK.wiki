# Setting up the environment

## Code from Git

We suggest using a  Git checkout outside of the `Interface\Addons` to develop WeakAuras. The Git repository does contain a few files not related to the addon but to the development of it that you should take advantage of. So checkout the repository to a different path and use `mklink /H` to link from the `Interface\Addons` folder to your Git checkout. 

*Important*: The checkout does not contain the needed libraries so you will have to either install those separately or copy the `Libs` folder from a WeakAuras package downloaded from Curse/WowAce into you checkout, it will then get ignored by Git and therefore not overwritten when you switch branches etc.


## A proper Editor

There are of course several good editors out there for Lua development, but we suggest using [Atom](https://atom.io/) or [Visual Studio Code](http://code.visualstudio.com/) since they have tons of good plugins available for Lua/WoW dev.

### Atom
 - [Language Lua WoW](https://atom.io/packages/language-lua-wow)
 - [Language ToC WoW](https://atom.io/packages/language-toc-wow)

### Visual Studio Code
 - [WoW Bundle](https://marketplace.visualstudio.com/items?itemName=Septh.wow-bundle)

## A Linter

### 1. Installing LuaRocks

Linters require you to have some sort of the Lua runtime installed on your computer. There are many ways to go about it, the most common involve using [LuaRocks](https://github.com/luarocks/luarocks), the package manager for Lua on Unix and Windows, to install them. For the actual linting to happen, you will need a plugin for your editor that talks to one of two tools:

### 2. Choosing a linter

#### luac
luac comes with the base LuaRocks and can be used as is.

With luac you will need to use a whitelist for globals since WoW comes with a lot of its own API and global variables that are not covered by base Lua linters. Therefore you use a whitelist that tells you linter which items are fine to access even though they are global.
An example list can be found [here](https://gist.github.com/Stanzilla/37d5b191c4f90769699fe5df0fefc6f4).

#### [Luacheck](https://github.com/mpeterv/luacheck)
Luacheck, which also serves as a static analyzer, needs a bit more effort to get going but also has a lot more options but you don't have to care about them as WeakAuras comes with a `.luacheckrc` config file that tells it what to do.

In order to be able to install Luacheck, you will need the [C++ build tools from Microsoft](http://landinghub.visualstudio.com/visual-cpp-build-tools).

If you're already using Visual Studio you can skip that step.
If you don't want to run LuaRocks from a Visual Studio Tools prompt every time, alter your `luarocks.bat` file to include `CALL "C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\Common7\Tools\VsDevCmd.bat"` (adjust for your version of Visual Studio) after the line that sets the `PATH`.

Now you can install it by running `luarocks install --local luacheck`

### Getting a plugin for your editor

#### Atom
 - [Base Linter](https://atom.io/packages/linter)
 - Plugins:
    - For luac:
 	- [Linter Lua](https://atom.io/packages/linter-lua)
 	- [Linter Lua Find Globals](https://atom.io/packages/linter-lua-findglobals)
 	- OR for Luacheck:
 	- [Linter Luacheck](https://atom.io/packages/linter-luacheck)

#### Visual Studio Code
 - Base Linter: Not needed
 - Plugins:
     - For luac:
	 - [Lua Linter](https://marketplace.visualstudio.com/items?itemName=dcr30.lualinter)
	 - OR for Luacheck:
	 - [Luachecker](https://marketplace.visualstudio.com/items?itemName=jjkim.lua-luachecker) (requires you to change the `luachecker.luacheck`setting to `luacheck.bat` manually. (bug)


## Code Style

For new code, we use 2-space indents and the following style for functions:

```lua
function RandomObject.DoStuff(triggernum)
if triggernum == 0 then
  trigger = data.trigger
  data.untrigger = data.untrigger or {}
  untrigger = data.untrigger
elseif data.additional_triggers and data.additional_triggers[triggernum] then
  trigger = data.additional_triggers[triggernum].trigger
  data.additional_triggers[triggernum].untrigger = 10 or {}
  untrigger = data.additional_triggers[triggernum].untrigger
end
```

Function names should be CamelCase.
