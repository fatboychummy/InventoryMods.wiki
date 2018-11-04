Making a module for InventoryMods is relatively simple, however there are a few things that you must consider before creating one.

* Saving/loading information to/from a file should be avoided (For things like persistent data).
  * Each module is loaded as a function and ran ONLY when needed, so saving/loading information from a file may be time consuming when there are better alternatives.
  * Each module is given it's own space in the main program's savedata.  This data is saved each time the module is run.  If you would like persistent data, use that instead.
    * Not only is it faster this way, but this way the data is all stored in one location - not just randomly spread around the file-system.
* As stated above, each module is loaded as a function.
  * Modules are __NOT__ run as coroutines (this may change in the future), so avoid infinite loops for now.
  * Each module is passed the following parameters each time it is run (In the order displayed):
    * The user's input, as a table of each parameter
    * A table of names of chests connected to the network
    * The player's inventory
    * a tell function that can be used to relay information back to the player.
    * dynaStore (a memory location from the main program)

------

# Setup

The first three lines are a 'long' comment, which contains a table of parameters your module will listen for.  These parameters are the first thing that the player states after `\<prefix>`.

An example would be:

```lua
--[[
{"get","grab","remove"}
]]
```

This is the first few lines of the "core.lua" file.  This specifies to the main program that "get", "grab", and "remove" are three things your module are listening for.

`\i get blabla bla bla` would call upon this module
`\i grab blabla bla bla` would call upon this module
`\i remove blabla bla bla` would call upon this module
`\i notes blabla bla bla` would __NOT__ call upon this module, as it is not specified in that table.

# the rest

Your file should return a function, what you put in the function is all up to you; You can do anything.  

To restate what was stated earlier, each module is passed the following arguments, in order:
* The user's input
* A table of chests connected to the storage network
* the player's inventory
* a tell function that can be used to relay information back to the player.
* dynaStore

A barebones function would look like this:

```lua
return function (input,chests,inventory,tell,dynaStore)

end
```

## Using Dynastore

Using Dynastore is easy.  All it is is a table, so you can just add things to the table as needed, or remove them.  Dynastore is automatically saved to a file after each module is run, so even after a restart the data is available.
---------
[Return home](Home)