# Character Lua Functions
## makeLuaCharacter(tag, character, isPlayer, x, y)
* `tag` - just tag  :/
* `character` - your character name
* `isPlayer` - should character flip it?
* `x` and `y` - the postions
## addLuaCharacter(tag, front = false)
Adds a Lua Character with the specified tag, either in front or behind the characters.
## changeLuaCharacter(tag, newCharacter) 
omg change lua character support :o (now you don't need made another make character for change character stuff)
* `tag` - The Lua Character tag
* `newCharacter` - new Character name
# Health icon Lua Functions
## makeLuaHealthIcon(tag, character, isPlayer)
* `tag` - just tag  :/
* `character` - your icon character name
* `isPlayer` - should icon flip it?
## addLuaHealthIcon(tag, front = false)
Adds a Lua Health icon with the specified tag, either in front or behind the characters.
## changeIcon(icon, character)
* `icon` - icon to change (iconP1, iconP2, The Lua Health icon tag)
* `character` - new icon name
# Precache Lua Functions
## Precache Stage
1. triggerEvent('Change Stage', precache stage name, '')
2. triggerEvent('Change Stage', the orginal stage, '')
## Precache Character
addCharacterToList(name, type, isPlayer)
For Lua Character
addCharacterLuaToList(name, type, isPlayer)
* `name` - character name
* `type` - character type (boyfriend, gf, dad)
* `isPlayer` - should character flip it?

## Explanation about Precache Stage
so uhh this way I Precache Stage to make more smooth (basically it fine now STOP USING PRECACHE IMAGE GUYS!)