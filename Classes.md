# Classes

## enumclass

See enums page.

## Spring

`Spring.new(startingPosition, goal)`

The `Spring` class is great for smooth visual effects. Springs are used for easing a value towards a goal, and they are great for any scenario in which the goal is changing constantly. An example for this would be a pet that follows close behind a player, but eases to a stop when they get close. The player is constantly moving around so the goal is always changing, but the Spring will account for this in its easing and make everything look nice and smooth.

The Spring constructor requires two parameters: starting position and goal. These need to share the same type, and that type can be anything that is compatible with standard mathematical operators (int, float, Vector3, etc).

In order to use the Spring class, you must call `Spring:Update(deltaTime)` each frame. You will also need to read the position property each frame and set the desired property to this value. Example usage (assuming the axis library has been initialized in another module):

```lua

_G.axisboot()

serve 'RunService'
include '/axis/classes/Spring'

-- Initialize stuff
local part = new('Part', workspace, { Anchored = true })
local spring = Spring.new(part.Position, Vector3.new()) -- The starting goal for this doesn't really matter because we're making it dynamic anyway

local function update(dt)
    -- Get the player position
    local root = localPlayer.Character and localPlayer.Character:FindFirstChild('HumanoidRootPart')
    if not root then return end

    -- Set the spring's goal to the player position
    spring:SetGoal(root.Position)
    spring:Update(dt)
    
    -- Set the part's position to the spring's eased position
    part.CFrame = CFrame.new(spring:GetPosition())
end

RunService.Heartbeat:connect(update)

```

## Switchboard

`Switchboard.new()`

The `Switchboard` class holds event connections so that they can all be disconnected with a simple `Switchboard:disconnect()` call. This is super useful for GUIs that have a lot of mouse listeners and stuff that doesn't automatically get unbound when it's destroyed. Also great for round-based architecture that needs to only listen for things during a certain game state. Just wrap any event connection in a `Switchboard:Bind()` call, and the connection will be stored in the Switchboard. Example usage:

```lua

_G.axisboot()

include '/axis/classes/Switchboard'

local board = Switchboard.new()
board:Bind(workspace.ChildAdded:connect(function(child)
    print('Child added')
end))
board:Bind(workspace.ChildRemoved:connect(function(child)
    print('Child removed')
end))

-- Once with the stuff connected
local part = new('Part', workspace) -- prints
local val = new('NumberValue', workspace) -- prints
wait()
part:Destroy() -- prints
val:Destroy() -- prints

-- This will disconnect all of the bound connections, so nothing below will print
board:disconnect()


local part = new('Part', workspace)
local val = new('NumberValue', workspace)
wait()
part:Destroy()
val:Destroy()
```

## Timer

`Timer.new(number interval, function action, bool fireOnStart = false)`

The `Timer` class is used for running time-based interval functions. If you want to autosave data every 30 seconds, a `Timer` would be great for that. The optional third parameter `fireOnStart` will cause the `action` function to run in the Timer's constructor if true.

```lua

_G.axisboot()

include '/axis/classes/Timer'

local function action()
    print('Timer hit')
end

local Timer = Timer.new(3, action, true) -- this will print 'Timer hit' at 0 seconds, 3 seconds, 6 seconds, and 9 seconds before getting disconnected

wait(10)

Timer:Disconnect()
```