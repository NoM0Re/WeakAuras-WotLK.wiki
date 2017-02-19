# Editors

There are of course several good editors out there for Lua development, but I suggest using Atom or Visual Studio Code since they have tons of good plugins available for Lua/WoW dev.

## Atom
 - Language Lua WoW: https://atom.io/packages/language-lua-wow
 - Language ToC WoW: https://atom.io/packages/language-toc-wow

## Visual Studio Code
 - WoW Bundle: https://marketplace.visualstudio.com/items?itemName=Septh.wow-bundle


## Linting

Linters require you to have some sort of the Lua runtime installed on your computer. There are two ways to go about it, both involve using [LuaRocks](https://github.com/luarocks/luarocks) which works on Unix and Windows. I always had a problem getting LuaRocks working out of the box on Windows, if you run into any problems, make sure to alter your `luarocks.bat` file to include `CALL "C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\Common7\Tools\VsDevCmd.bat"` (adjust for your version of Visual Studio) after the line that sets the `PATH`. Then you can decide if you want to use a linting plugin that uses luac or luajit or [Luacheck](https://github.com/mpeterv/luacheck) which also serves as a static analyzer.

If you have that working, you need a linting plugin for your editor:

### Atom
 - Base Linter: https://atom.io/packages/linter
 - Plugins:
 	- Linter Lua: https://atom.io/packages/linter-lua
 	- Linter Lua Find Globals https://atom.io/packages/linter-lua-findglobals
 	- OR
 	- Linter Luacheck: https://atom.io/packages/linter-luacheck

### Visual Studio Code
 - Base Linter: Not needed
 - Plugins:
	 - Lua Linter: https://marketplace.visualstudio.com/items?itemName=dcr30.lualinter
	 - OR
	 - Luachecker: https://marketplace.visualstudio.com/items?itemName=jjkim.lua-luachecker
	 - vscode-luacheck: https://marketplace.visualstudio.com/items?itemName=dwenegar.vscode-luacheck


# Code Style

We use 2-space indents throughout the whole project. 