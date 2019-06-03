# Overview

The axis library is a collection of common classes and functions for making development a lot easier and more satisfying. On this page you'll find a list of links to other components of the library, as well as sample usage of the library and a list of functions that are placed in the namespace of each module that includes the library.

# Axis components:

- [classes](https://github.com/jbmunsell/axis/wiki/Classes)
- control
- data
- graphics
- network
- util

# How to use

Before the axis library can be used in a script, it must be initialized. To initialize the library, one must require the axis boot script and call the function that it returns. This should be done at the root level of both the server and the client to initialize the library in both function environments. The library is initialized with this line of code (this only needs to be called once on the server and once on the client):

```lua
require(game:GetService('ReplicatedStorage').src.lib.axis.boot)()
```

Standard practice is to utilize the axis library in every module script in the game. This is easily accomplished by creating a code snippet in your text editor of choice for new modules that includes the axis boot function. Using the library in a script is as easing as calling `_G.axisboot()` at the beginning of the script. This places several functions in the module's namespace, which are listed below. A good idea is to have your script editor's color scheme recognize these functions as special globals so that they stand out from other functions.

## Variables

### localPlayer

The library automatically creates a `localPlayer` variable for easy access by all client scripts.

## Functions

### log

`log(string output, ...)`

The `log` function is a print function that automatically calls `string.format` on the arguments that are passed, and prepends the name of the module that called the function at the beginning of the output. For example:

```lua
-- TestScript.lua

local function getDay()
   return 'Tuesday'
end

print('Hello world!') -- The following code simply prints 'Hello world!'

log('Hello world! It\'s currently %s.', getDay()) -- Will print '[TestScript] Hello world! It's currently Tuesday.'
```

### whisper

`whisper(string output, ...)`

`whisper` is identical to `log`, but will only actually print things to the output if the `VERBOSE` flag is enabled (see Flags). 

### warn

`warn(string output, ...)`

`warn` wraps the standard library's `warn` function in a `string.format`, so you can do this:

```lua
if not localPlayer:FindFirstChild('socket') then
    warn('No socket found for player %s', localPlayer.Name)
end
```

### logtable

`logtable(table t)`

`logtable` will recursively print the contents of an entire table with a proper indented structure.

```lua
local tb = { x = 5, y = 'jackson', z = { 'a', 'b' }
logtable(tb)

-- The output will show the following:
--   [x]: 5
--   [y]: jackson
--   [z]
--        [1]: a
--        [2]: b
```

### get

`get(string path)`

`get` is one of the most important functions in the axis library. It provides a shortcut to accessing objects in the game tree. The function accepts a string path and will safely try to access that object. The string path must begin with a valid link to a game directory, and here is a list of the valid links:

- `/axis` (links to `game.ReplicatedStorage.src.lib.axis`)
- `/lib` (links to `game.ReplicatedStorage.src.lib`)
- `/enum` (links to `game.ReplicatedStorage.src.enum`)
- `/data` (links to `game.ReplicatedStorage.src.data`)
- `/res` (links to `game.ReplicatedStorage.res`)
- `/shared/src` (links to `game.ReplicatedStorage.src`)
- `/server/src` (links to `game.ServerScriptService.src`)
- `/client/src` (links to `game.Players.LocalPlayer.PlayerScripts.src`)
- `workspace` (links to `workspace`)

The function will error if you pass a path that doesn't start with one of the links listed above.

Both dots and slashes can be used to denote parent-child relationships.

Sample usage:

```lua
local gui = get('/res/gui')
local gui2 = get('/res.gui') -- This is also valid, and equivalent to the above line
local kernelScript = get('/server/src/root/Kernel')
local map = get('workspace.functional.map')
local bad = get('Players.LocalPlayer') -- This will error, because the path doesn't begin with a valid link
```

### serve

`serve(string serviceName)

The `serve` function places a Roblox service in the current function environment with a variable identifier that is the same as the string name of the service. Nifty shorthand for using Roblox services in scripts. For example, the following two lines are equivalent:

```lua
local UserInputService = game:GetService('UserInputService')

serve 'UserInputService'
```

### include

`include(string path)`

One of the best aspects of the axis library, the `include` function works in a similar fashion to the `serve` function, but with modules instead of services. The `include` function takes a single string path, and it calls the `get` function to fetch the module at the provided path. Then it requires the module and places the contents in the current function environment with a variable identifier that is the same as the string name of the module. For example, the following two lines are equivalent:

```lua
local Kernel = require(game:GetService('ServerScriptService').src.root.Kernel)

include '/server/src/root/Kernel'
```

### new

`new(string classname, Instance parent, table properties)`

The `new` function works the same as `Instance.new`, but takes a third parameter, which is a table of properties. The function will create an object of the given class, set the properties (if provided), and then set the parent of the object. Sample usage:

```lua
new('NumberValue', workspace, { Name = 'Turns', Value = 5 })

-- Equivalent to

local val = Instance.new('NumberValue')
val.Name = 'Turns'
val.Value = 5
val.Parent = workspace
```

### clone

`clone(Instance object, Instance parent, table properties)`

The `clone` function works in a similar way to the `new` function. The first parameter it takes is an object that should be cloned, followed by the parent of the new clone, and third is a table of properties for the new clone. Example usage:

```lua
local part = clone(get('/res/parts/Part'), workspace, { Name = 'NewPart' })

-- Equivalent to

local part = game:GetService('ReplicatedStorage').res.parts.Part:clone()
part.Name = 'NewPart'
part.Parent = workspace
```